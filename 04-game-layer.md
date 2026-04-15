# CFXDevKit — Game Engine Integration Layer

## `cfxdevkit/game`

> **Scope:** A dedicated integration layer that bridges Phaser 3 (and future game engines) with the Conflux blockchain. Provides framework-agnostic on-chain game primitives, a Phaser 3 plugin, and a React bridge — so game developers focus on gameplay, not Web3 plumbing.

---

## Why a Dedicated Game Layer?

Currently the ecosystem has two blockchain games:

| Project | Problem |
|---|---|
| `chainbrawler` | Built its own wallet hooks, contract bindings, and React↔Phaser bridge from scratch |
| `conflux-phaser` | Uses RainbowKit directly with no shared abstractions; game template but not a library |

Every new blockchain game on Conflux starts from zero. A shared `cfxdevkit/game` layer gives game devs:

- Pre-wired wallet and transaction handling inside Phaser scenes
- Typed contract bindings for common on-chain game patterns (characters, items, leaderboards, turn-based combat)
- React↔Phaser event bridge (wallet connect flow lives in React, game rendering in Phaser)
- Asset loading helpers for on-chain metadata (NFT images, on-chain SVGs)
- Optimistic UI helpers (show move immediately, confirm on-chain in background)

---

## Repository Structure

```
cfxdevkit/game/
├── packages/
│   ├── game-core/        @cfxdevkit/game-core    — framework-agnostic
│   ├── phaser/           @cfxdevkit/phaser        — Phaser 3 plugin
│   └── react-phaser/     @cfxdevkit/react-phaser  — React bridge
├── examples/
│   ├── minimal/          Minimal Phaser + wallet example
│   ├── nft-game/         NFT character game example
│   └── turn-based/       Turn-based on-chain combat example
└── docs/
```

---

## Package: `@cfxdevkit/game-core`

> Framework-agnostic. Works with Phaser, Three.js, PixiJS, or any rendering engine. Pure TypeScript game state + blockchain binding layer.

```mermaid
graph TD
    subgraph game_core["@cfxdevkit/game-core"]
        state["GameStateManager\n(sync on-chain state to local store)"]
        player["PlayerManager\n(character NFT · stats · equipment)"]
        session["GameSession\n(session key for gasless moves)"]
        registry["ContractRegistry\n(GameRegistry · NFTItems · Leaderboard)"]
        events["OnChainEventBus\n(listen to contract events,\nemit to game engine)"]
        optimistic["OptimisticUpdater\n(apply move locally,\nconfirm on-chain async)"]
        tx_queue["TxQueue\n(batch low-value moves,\nflush every N blocks)"]
        metadata["NFTMetadataResolver\n(resolve on-chain SVG · IPFS · Arweave)"]
    end

    state --> registry
    player --> registry
    session --> tx_queue
    optimistic --> tx_queue
    events --> state

    core_dep["@cfxdevkit/sdk\n(ClientManager · ContractReader)"] --> game_core
    contracts_dep["@cfxdevkit/contracts\n(GameRegistry ABI · NFTItems ABI)"] --> registry
    security_dep["@cfxdevkit/security\n(session key encryption)"] --> session
```

### Key Interfaces

```typescript
// Game character / player
interface OnChainCharacter {
  tokenId: bigint;
  owner: Address;
  class: CharacterClass;        // Warrior | Tank | Defender | Rogue
  stats: { hp: number; attack: number; defense: number; luck: number };
  equipment: EquipmentSlot[];
  xp: bigint;
  level: number;
}

// Turn-based combat move
interface CombatMove {
  skill: number;         // ability index
  targetId?: bigint;     // for targeted abilities
  seed: Hex;             // client-provided randomness
}

// Gasless session key pattern
interface GameSession {
  sessionKey: PrivateKeyAccount;
  authorizedUntil: bigint;     // block number
  maxGasPerTx: bigint;
  allowedContracts: Address[];
}

// Optimistic state update
interface OptimisticUpdate<T> {
  localState: T;           // applied immediately
  txHash: Promise<Hash>;   // resolves when confirmed
  rollback: () => void;    // called on revert
}
```

---

## Package: `@cfxdevkit/phaser`

> Phaser 3 plugin. Adds a `blockchain` namespace to the Phaser game object and injects wallet connectivity into the scene lifecycle.

```mermaid
graph TD
    subgraph phaser_pkg["@cfxdevkit/phaser (Phaser 3 plugin)"]
        plugin["ConfluxPlugin\n(Phaser.Plugins.BasePlugin)"]
        scene_mixin["BlockchainSceneMixin\n(extends Phaser.Scene)"]
        wallet_bridge["WalletBridge\n(emit wallet events into Phaser EventEmitter)"]
        asset_loader["OnChainAssetLoader\n(Phaser Loader plugin for NFT images)"]
        ui_components["Blockchain UI Components\n(Phaser GameObjects)"]
    end

    plugin --> wallet_bridge
    plugin --> asset_loader

    scene_mixin --> scene_hooks["Scene lifecycle hooks\nonWalletConnected()\nonTxConfirmed()\nonBlockAdvance()\nonSessionExpired()"]
    scene_mixin --> game_state["this.blockchain.gameState\n(OnChainCharacter · inventory · leaderboard)"]
    scene_mixin --> actions["this.blockchain.actions\n(attack() · move() · claimReward()\nequipItem() · mintCharacter())"]
    scene_mixin --> session["this.blockchain.session\n(gasless moves via session key)"]

    asset_loader --> nft_texture["game.textures.add('nft-{id}')\nfrom on-chain SVG or IPFS"]

    ui_components --> wallet_btn_obj["WalletButton\n(Phaser.GameObjects.DOMElement)"]
    ui_components --> tx_toast["TxToast\n(on-screen confirmation feedback)"]
    ui_components --> chain_badge["ChainBadge\n(network indicator)"]

    game_core_dep["@cfxdevkit/game-core"] --> scene_mixin
    game_core_dep --> wallet_bridge
```

### Usage in a Phaser Scene

```typescript
import Phaser from 'phaser';
import { BlockchainSceneMixin } from '@cfxdevkit/phaser';

class BattleScene extends BlockchainSceneMixin(Phaser.Scene) {
  player!: OnChainCharacter;

  async create() {
    // Load player from chain
    this.player = await this.blockchain.gameState.loadCharacter(this.blockchain.address!);

    // Spawn sprite from on-chain NFT image
    await this.blockchain.loadNFTTexture(this.player.tokenId);
    this.add.image(400, 300, `nft-${this.player.tokenId}`);

    // Listen for chain events
    this.blockchain.on('onTxConfirmed', ({ action, result }) => {
      if (action === 'attack') this.playCombatAnimation(result);
    });
  }

  async onAttackPressed() {
    // Optimistic: animate immediately, confirm async
    const update = await this.blockchain.actions.attack({
      skill: 0,
      targetId: this.enemy.tokenId,
      seed: crypto.getRandomValues(new Uint8Array(32)),
    });
    this.playCombatAnimation(update.localState);
    await update.txHash; // confirmed on-chain
  }
}
```

---

## Package: `@cfxdevkit/react-phaser`

> React↔Phaser bridge. The wallet connection, account UI, and DeFi interactions live in React. The game canvas lives in Phaser. This package wires them together cleanly via a shared event bus and context.

```mermaid
graph TD
    subgraph react_phaser["@cfxdevkit/react-phaser"]
        provider["<GameProvider>\n(React context — wraps wagmi + game state)"]
        canvas["<PhaserCanvas>\n(React component that mounts Phaser)"]
        event_bus["EventBus\n(React ↔ Phaser communication)"]
        hooks["React hooks"]
        overlay_comps["Overlay components\n(rendered in React, positioned over canvas)"]
    end

    provider --> game_context["GameContext\n{ address · character · session\n· connected · chainId }"]
    provider --> game_state_sync["GameStateSync\n(polls / subscribes chain\nand pushes to Phaser via EventBus)"]

    canvas --> phaser_init["Phaser.Game init\n(auto-configures ConfluxPlugin)"]
    canvas --> resize_handler["Responsive resize handler"]

    event_bus --> react_to_phaser["React → Phaser events\nWALLET_CONNECTED\nCHARACTER_SELECTED\nSCENE_CHANGE_REQUEST\nSETTINGS_UPDATE"]
    event_bus --> phaser_to_react["Phaser → React events\nOPEN_SHOP\nSHOW_LEADERBOARD\nREQUEST_SIGN\nGAME_OVER"]

    hooks --> use_character["useCharacter()\n→ { character · isLoading · refresh }"]
    hooks --> use_game_session["useGameSession()\n→ { session · createSession · revokeSession }"]
    hooks --> use_leaderboard["useLeaderboard(epochId)\n→ { entries · myRank · prize }"]
    hooks --> use_inventory["useInventory()\n→ { items · equip · transfer }"]
    hooks --> use_combat["useCombat()\n→ { pendingMoves · history · result }"]

    overlay_comps --> wallet_overlay["<WalletOverlay />\n(connect + account dropdown)"]
    overlay_comps --> inventory_overlay["<InventoryPanel />\n(drag-drop equipment)"]
    overlay_comps --> leaderboard_overlay["<LeaderboardModal />"]
    overlay_comps --> tx_status["<TxStatusBar />\n(pending tx indicator)"]
    overlay_comps --> shop_overlay["<ShopModal />\n(buy items with CFX/tokens)"]

    web_dep["@cfxdevkit/wallet-connect\n(wagmi + ConnectKit)"] --> provider
    game_core_dep["@cfxdevkit/game-core"] --> provider
    phaser_dep["@cfxdevkit/phaser"] --> canvas
```

### Usage

```tsx
import { GameProvider, PhaserCanvas, useCharacter, useGameSession } from '@cfxdevkit/react-phaser';
import { WalletConnect } from '@cfxdevkit/wallet-connect';
import { BattleScene, MainMenuScene } from './scenes';

export function GameApp() {
  return (
    <GameProvider
      phaserConfig={{
        width: 1280,
        height: 720,
        scenes: [MainMenuScene, BattleScene],
      }}
      contracts={{
        gameRegistry: '0xGameRegistryAddress',
        nftItems: '0xNFTItemsAddress',
      }}
    >
      {/* Wallet UI lives in React */}
      <WalletConnect />

      {/* Phaser canvas */}
      <PhaserCanvas className="game-canvas" />

      {/* Overlays rendered in React, positioned over canvas */}
      <InventoryPanel />
      <LeaderboardModal />
      <TxStatusBar />
    </GameProvider>
  );
}

// Access game state in any React component
function HUD() {
  const { character } = useCharacter();
  const { session, createSession } = useGameSession();

  return (
    <div className="hud">
      <span>HP: {character?.stats.hp}</span>
      {!session && (
        <button onClick={() => createSession({ durationBlocks: 1000n })}>
          Start Gasless Session
        </button>
      )}
    </div>
  );
}
```

---

## Complete Game Integration Flow

```mermaid
sequenceDiagram
    participant USER as Player
    participant REACT as React (UI layer)
    participant PHASER as Phaser (game engine)
    participant CHAIN as Conflux Blockchain

    Note over USER,CHAIN: Game startup
    USER->>REACT: Open game URL
    REACT->>REACT: Render <GameProvider> + <PhaserCanvas>
    REACT->>PHASER: Init Phaser with ConfluxPlugin
    PHASER-->>REACT: ready event

    Note over USER,CHAIN: Wallet connection
    USER->>REACT: Click <WalletConnect>
    REACT->>REACT: ConnectKit modal
    USER->>REACT: Approve wallet connection
    REACT->>PHASER: EventBus.emit(WALLET_CONNECTED, { address })
    PHASER->>CHAIN: loadCharacter(address)
    CHAIN-->>PHASER: OnChainCharacter data
    PHASER->>PHASER: spawn character sprite, start MainScene

    Note over USER,CHAIN: Session key (gasless moves)
    USER->>REACT: Click "Start Gasless Session"
    REACT->>CHAIN: authorize session key (1 tx, user signs)
    CHAIN-->>REACT: session active
    REACT->>PHASER: EventBus.emit(SESSION_ACTIVE, { sessionKey })

    Note over USER,CHAIN: Gameplay (optimistic)
    USER->>PHASER: Press attack
    PHASER->>PHASER: OptimisticUpdater: apply move locally
    PHASER->>PHASER: Play combat animation immediately
    PHASER->>CHAIN: send tx via session key (gasless, no popup)
    CHAIN-->>PHASER: TxConfirmed event
    PHASER->>PHASER: Reconcile with confirmed state

    Note over USER,CHAIN: Shop / Inventory (React overlay)
    USER->>PHASER: Press Shop button
    PHASER->>REACT: EventBus.emit(OPEN_SHOP)
    REACT->>REACT: Show <ShopModal>
    USER->>REACT: Buy item
    REACT->>CHAIN: mintItem() tx (user signs)
    CHAIN-->>REACT: NFT minted
    REACT->>PHASER: EventBus.emit(INVENTORY_UPDATED)
    PHASER->>PHASER: Refresh inventory display
```

---

## On-Chain Game Contract Patterns

The `contracts-factory` repository maintains the Solidity contracts that `@cfxdevkit/game-core` binds to. Standard patterns:

```mermaid
graph TD
    subgraph contracts["Game contracts in cfxdevkit/contracts-factory"]
        GameRegistry["GameRegistry.sol\n(character registry · ownership\ncombat stats · XP · level)"]
        NFTItems["NFTItems.sol\n(ERC-1155 equipment\nstat bonuses · rarity)"]
        Leaderboard["EpochLeaderboard.sol\n(timed epoch scores\nCFX prize pool · distribution)"]
        SessionKeyAuth["SessionKeyAuth.sol\n(authorize ephemeral keys\nfor gasless gameplay)"]
        TreasuryPool["TreasuryPool.sol\n(entry fees · prize pools\nautomated distribution)"]
        RandomOracle["RandomOracle.sol\n(VRF-seeded randomness\nfor fair combat)"]
    end

    GameRegistry --> NFTItems
    GameRegistry --> SessionKeyAuth
    Leaderboard --> TreasuryPool
    GameRegistry --> RandomOracle
```

---

## Migration from Current State

| Current | Moves to |
|---|---|
| `chainbrawler/packages/core` (game types + blockchain hooks) | Extract reusable parts → `@cfxdevkit/game-core` |
| `chainbrawler/packages/react` (React providers + hooks) | Extract reusable parts → `@cfxdevkit/react-phaser` |
| `chainbrawler/packages/contract` (game contracts) | Move Solidity → `contracts-factory/contracts/game/` |
| `conflux-phaser` (Phaser + RainbowKit wiring) | Refactor to use `@cfxdevkit/phaser` + `@cfxdevkit/react-phaser` |

**Result:** `chainbrawler` and `conflux-phaser` both become thin consumers of shared game layer packages, with their own game-specific logic remaining in their repos.

---

## Supported Game Patterns

| Pattern | Support |
|---|---|
| Fully on-chain game state | ✅ `GameRegistry` + `@cfxdevkit/game-core` |
| NFT characters and items | ✅ `NFTItems` + `NFTMetadataResolver` |
| Gasless gameplay (session keys) | ✅ `SessionKeyAuth` + `GameSession` |
| Optimistic UI (instant feedback) | ✅ `OptimisticUpdater` + `TxQueue` |
| Turn-based on-chain combat | ✅ `CombatMove` + `RandomOracle` |
| Epoch leaderboards + rewards | ✅ `EpochLeaderboard` + `TreasuryPool` |
| Phaser 3 (2D games) | ✅ `@cfxdevkit/phaser` |
| React-based UI + wallet overlays | ✅ `@cfxdevkit/react-phaser` |
| Three.js / PixiJS / Babylon.js | 🔲 Future (via `@cfxdevkit/game-core` adapters) |
| Mobile (React Native) | 🔲 Future |
