# PeerSync

**A distributed world synchronization platform for peer-hosted games.**

PeerSync lets groups of players seamlessly hand off locally-hosted game worlds between trusted peers — no dedicated servers, no port forwarding, no manual save copying. Instead of keeping a server online indefinitely, PeerSync treats the *save file itself* as the portable, collaborative artifact.

---

## The Problem

Most peer-hosted multiplayer games (Minecraft, Terraria, Stardew Valley, etc.) rely on one player's machine acting as both client and server. This creates a structural dependency:

- The world only exists on one computer.
- When the host leaves, everyone disconnects.
- Transferring hosting requires manually copying save files.
- Manual transfers are error-prone and frequently produce corrupted or outdated saves.

## The Solution

PeerSync treats the game world as a **distributed, versioned asset** backed by Git. Any trusted participant can become the new host by pulling the latest world state and launching the game locally — in one click.

> The save file is the server.

---

## Goals

- ✅ No dedicated server or cloud-hosted game server
- ✅ No manual save file transfers
- ✅ One-click host handoff
- ✅ Automatic backups with full version history
- ✅ Conflict prevention via a single-writer lock system
- ✅ Extensible adapter architecture for multiple games

## Non-Goals

PeerSync is explicitly **not** a networking tool. It does not provide:

- Live host migration
- Multiplayer networking or NAT traversal
- Port forwarding or proxying
- VPN functionality

Games continue to use their existing networking stack. PeerSync only manages the save data.

---

## Architecture

```
         Git Remote
      (GitHub / Gitea / etc.)
               │
   ┌───────────┴───────────┐
   │                       │
PeerSync               PeerSync
(Player A)             (Player B)
   │                       │
   │                       │
Local World            Local World
   │                       │
   └─────────Game──────────┘
```

The remote Git repository is the **single source of truth**. Only one player holds write access at a time. Everyone else is read-only until the lock is released.

---

## Core Principles

### 1 — Single Writer

Only one player may modify the world at any given time. This eliminates merge conflicts entirely. When a player acquires the lock, all other peers are blocked from launching until the lock is released and changes are pushed.

### 2 — Immutable Session History

Every hosting session is recorded as a Git commit with structured metadata:

```
Commit 54
Host:     Kevin
Duration: 2h 14m
Notes:    Found Nether Fortress
```

This enables rollback, auditing, branching for experiments, and future automatic changelog generation.

### 3 — Transparent Synchronization

The user never interacts with Git directly. Internally, PeerSync handles the full lifecycle automatically:

```
Pull → Verify → Backup → Acquire Lock → Launch Game
                                              ↓
                          Release Lock ← Push ← Commit ← Repair Save ← Game Closes
```

---

## World States

A world moves through three states:

| State | Description |
|---|---|
| **Available** | No active host. Any peer may acquire ownership. |
| **Locked** | One peer owns the world. No one else may launch it. |
| **Synchronizing** | The owner has exited. Changes are being committed and pushed. |

---

## The Lock System

Because Git cannot merge binary game files (e.g., Minecraft region files), PeerSync enforces strict single-writer access through a lock mechanism.

**Lock metadata includes:**

- Owner name
- Acquisition timestamp
- Machine ID
- Session ID
- Game version

### Crash Recovery

If the host crashes before releasing the lock, PeerSync detects the missing heartbeat, times out, and offers recovery options:

- Reclaim the lock and resume
- Restore the last committed state
- Continue from the latest autosave

---

## World Verification

Before any game launch, PeerSync performs a full verification pass:

- [ ] File hash integrity
- [ ] Repository state (no pending merges or dirty index)
- [ ] Game version compatibility
- [ ] Lock ownership confirmed

Only after all checks pass is the game launched.

---

## Backup Strategy

Every session automatically produces a timestamped zip archive:

```
Backups/
└── 2026-07-13_18-22.zip
```

Rollback to any previous session is always available.

---

## Minecraft-Specific Challenges

Minecraft introduces several technical edge cases that PeerSync handles through its Minecraft adapter.

### Player Inventory on Host Change

Minecraft stores the *host player's* state inside `level.dat`, while all other players live in `playerdata/`. Without intervention, switching hosts produces incorrect inventory, position, health, and XP for the new host.

**Solution:** Before launch, PeerSync reads the new host's UUID, reads their `UUID.dat` file, and rewrites the `level.dat` player tag accordingly. The new host always loads their own correct state.

### Binary Region Files

Terrain is stored in binary `.mca` region files that Git cannot merge.

**Solution:** The single-writer lock prevents concurrent modifications entirely. There is never a merge to perform.

### Unexpected Shutdown

Power loss, crashes, and blue screens can leave the world in a partially written state.

**Solution:** Automatic recovery via heartbeat monitoring and the crash recovery flow described above.

### Why Not Sync While Playing?

Minecraft writes chunks, entities, and block updates continuously during a session. Synchronizing mid-session risks data corruption. PeerSync only synchronizes *after* the game exits cleanly.

---

## Session Metadata

Each commit contains structured session data:

| Field | Example |
|---|---|
| Host | Kevin |
| Start Time | 2026-07-13 18:22 |
| End Time | 2026-07-13 20:36 |
| Duration | 2h 14m |
| Game Version | 1.21.4 |
| Player Count | 4 |
| Notes | Entered the Nether, crafted Diamond Armor |

Future versions will use this data to generate automatic changelogs per session.

---

## Adapter Architecture

Game support is implemented through a shared adapter interface, keeping the core engine fully game-agnostic:

```
peersync/
├── core/
│   ├── git/
│   ├── locks/
│   ├── backup/
│   ├── launcher/
│   └── session/
│
├── adapters/
│   ├── minecraft/
│   ├── terraria/
│   ├── stardew/
│   └── valheim/
│
├── ui/
└── docs/
```

Each adapter implements a common interface:

```
IGameAdapter
├── Launch()
├── Verify()
├── Repair()
├── Backup()
└── CommitMetadata()
```

Minecraft's `level.dat` rewriting is simply one implementation of the `Repair()` hook. Adding a new game means writing a new adapter — the core engine requires no changes.

---

## Internal Components

```
GUI
 └── Core Engine
      ├── Git Manager       — clone, fetch, pull, commit, push, rollback
      ├── Lock Manager      — acquire, heartbeat, timeout, recovery
      ├── Backup Manager    — session zips, retention policy
      ├── Adapter System    — per-game locate / validate / repair / launch
      ├── Save Repair       — pre-launch state correction
      ├── Session Manager   — metadata, lifecycle tracking
      └── Configuration     — TOML-based settings
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Rust |
| GUI | Tauri + React |
| Git | libgit2 |
| Configuration | TOML |
| Serialization | Serde |
| Save Repair | Adapter API |
| Packaging | Tauri Bundler |

---

## Supported Games

| Game | Status |
|---|---|
| Minecraft | ✅ Initial target |
| Terraria | 🗓 Planned |
| Stardew Valley | 🗓 Planned |
| Factorio | 🗓 Planned |
| Project Zomboid | 🗓 Planned |
| Valheim | 🗓 Planned |

---

## Security

PeerSync assumes all participants are **trusted peers**. It is not designed to prevent cheating or enforce competitive fairness. Future versions may add:

- Signed commits
- Player identity verification
- Checksum validation

---

## Roadmap

- [ ] Multi-world support
- [ ] Full GUI
- [ ] Discord Rich Presence
- [ ] Steam process detection
- [ ] Automatic mod verification
- [ ] Cross-platform builds
- [ ] Plugin system
- [ ] Save compression and incremental backups
- [ ] World analytics dashboard
- [ ] Remote session notifications
