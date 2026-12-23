# First Playable Delivery: Design Spec

**Status:** Approved design baseline, with approved amendments (planning only) | **Version:** 0.4 | **Date:** 23 December 2026
**Source of truth:** [MASTER_PLAN.md](MASTER_PLAN.md). If the two conflict, the master plan wins.

**Goal:** one delivery that is fun enough for someone to voluntarily play again (§19).

## 1. Confirmed decisions

From the master plan (section shown) or approved on 23 December 2026 (marked "Approved").

- One Roblox place, set on the bright coastal Starter Island (§5.3, §5.4).
- Core actions: move, interact, pick up, carry, drop/recover, deliver (§12.1).
- Mobile is designed for first (§2.3).
- Dropping a package creates a new problem and does not end the run (§7.3).
- The server decides whether a delivery is complete and what it pays (§13.4).
- One Standard package, one route and three obstacles (Approved).
- The coastal setting, the obstacles in section 2.1 and the package recovery approach (Approved).
- Carrying uses soft physics first, with a rigid hold as the fallback (Approved).
- The prototype is designed for solo play. Two-player tests only verify networking and synchronization (Approved).
- A package that slides into the delivery zone loose still counts, subject to the server checks in section 2.5 (Approved).
- Checkpoints are optional recovery aids, never a delivery requirement. Players can skip any or all of them (Approved, version 0.3).
- Shortcuts and unconventional routes are allowed (Approved, version 0.3).
- Water is a hazard and natural boundary, not an ordinary shortcut. Entering it triggers the recovery rules in section 2.4, and its edge must be visually clear (Approved, version 0.4).
- No throwing and no saved progress in this version (Approved).
- No software installation, Roblox place or scripting until planning is finished (Approved).

## 2. Proposed mechanics

The general direction is approved. The detailed rules here are proposals, and every number is a provisional starting value to adjust after playtesting. Distances are in studs, Roblox's unit of length.

### 2.1 Start, destination and route

The player spawns at a small **Courier Depot** pad, facing a package about 30 studs away. The destination is the **Lighthouse Keeper's door**. The lighthouse is tall enough to see from the start, so the goal is always clear.

```
[Depot] > [Package] > Street > (1) GAP > CP1 > Harbour path > (2) PLATFORM > CP2
                                                                              |
                 [Lighthouse door] < Slope < CP3 < (3) SWEEPER < Market lane <+
```

| # | Section | Length | What happens | Purpose |
|---|---|---|---|---|
| 0 | Street | 130 | Wide, flat and safe | Learn how the package sways |
| 1 | **Gap** | 90 | Jump a 5-stud gap over a shallow, dry ditch | First jump while carrying |
| | *Checkpoint 1* | | | |
| 2a | Harbour path | 80 | Gentle turns; the platform is visible ahead | Rest and preview |
| 2b | **Moving platform** | 60 | Ride a wide platform across the water. It takes 5 s to cross and waits 2 s at each side | Timing and balance |
| | *Checkpoint 2* | | | |
| 3a | Market lane | 100 | Slightly narrower, with stalls to bump into | Physical comedy |
| 3b | **Sweeping bar** | 60 | A slow, waist-high bar swings across the lane. Wait, walk past or jump it | Final test |
| | *Checkpoint 3* | | | |
| 4 | Slope to the door | 140 | Gentle climb with no hazard | Relief and finish |

The carried route is about 660 studs. Each obstacle is visible in full before the player reaches it, has a safe place to wait, and is marked by shape and movement as well as color.

### 2.2 Package

| Action | Rule |
|---|---|
| **Pick up** | Within 8 studs of the package, a prompt appears. One press picks it up |
| **Carry** | Held low in front so it does not block the view. It sways and bumps into scenery but does not collide with its carrier. Walking speed drops slightly, from 16 to 14 studs per second. Jumping is allowed |
| **Drop** | The same button sets it down in front of the player |
| **Knocked loose** | A sweeper hit, or the package being snagged too far from the player, breaks the hold. It can be picked up again after 0.5 s |
| **Pick up again** | Walk over and pick it up by hand. A marker points to it whenever it is not being carried |

The Standard package cannot be damaged. Package condition belongs to the later Fragile type.

### 2.3 Controls

| Action | Mobile | PC | Controller |
|---|---|---|---|
| Move | Left thumbstick | WASD | Left stick |
| Camera | Drag on the right side | Hold right mouse and move | Right stick |
| Jump | Jump button | Space | A |
| Pick up / drop | One large button near Jump | E | X |
| Return Package (when offered) | On-screen button | R | D-pad down |

Prompts show the control for the device in use. The pick up / drop button changes its icon and label to match what it will do.

### 2.4 Checkpoints and recovery

Checkpoints are optional. They only give players a convenient place to recover, and skipping them never prevents a successful delivery. Each works independently, so skipping one does not stop a later one from activating.

A checkpoint activates once per run, when the player crosses it **while carrying the package**. The player is told in three ways:

- **In the world:** a flag rises and the checkpoint lights up. Both stay that way for the rest of the run.
- **On screen:** "Checkpoint reached!" appears with a check mark for about 2 s, clear of the controls and the route ahead.
- **By sound:** a short, cheerful chime plays, different from the pickup and delivery sounds.

The visible feedback works with sound off and does not rely on color alone. Checkpoints hold progress for the current run only; nothing is saved after the player leaves. Crossing an inactive checkpoint without the package shows a short "Bring the package here" hint instead.

A **recovery** is any time the game moves the package back to the last checkpoint, whether automatically or through the Return Package button. "Last checkpoint" means the activated checkpoint furthest along the route, so going back never moves the recovery point backward. If none has been activated, the depot is used.

| Situation | Result | Counts as a recovery? |
|---|---|---|
| Package is dropped or knocked loose, then picked up by hand | Play continues from where it landed | No |
| Player falls into the ditch | No reset. A ramp leads back to the start of the gap | No |
| Package falls into the ditch | It stays there to be collected | No |
| Player falls into the water while carrying | Player and package return to the last checkpoint | **Yes** |
| Player falls into the water without the package | Only the player returns to the last checkpoint | No |
| Package alone falls into the water or leaves the map | It returns to the last checkpoint after 2 s, and the marker points to it | **Yes** |
| Package is stuck | Return Package appears once it has been uncarried for 10 s. Pressing it moves the package to the last checkpoint | **Yes**, when pressed |
| Player's character is reset | The package drops where it was. The player returns to the last checkpoint | No, unless the package is then moved back |
| Player leaves the game | The delivery ends with no reward, and the package resets to the depot | Not applicable |

The timer keeps running through every recovery. A recovery costs time and may cost the third star, but it never ends the run.

### 2.5 Completion and temporary rewards

1. The contract becomes active and the timer starts at the first pickup.
2. The package must stay inside the marked door area for 0.5 s. It can be carried in or slide in loose.
3. The server runs the checks below. If all of them pass, the keeper takes the package and a short celebration plays.
4. The results screen shows time, recoveries, stars, coins and a large **Deliver again** button.

**Required server checks before awarding completion:**

| Check | Requirement |
|---|---|
| Correct package | It is the active package assigned to this contract, not another object or a copy from an earlier run |
| Correct zone | The server's own check finds the package inside this contract's delivery zone for the full 0.5 s. A message or touch event from the player's device is never enough on its own |
| Valid contract | The contract is active, began with a valid pickup, and has not already been completed or ended |

Checkpoints are not part of these checks. A delivery with none activated is just as valid, and so is one that uses a shortcut.

The checks are the same for carried and loose packages; a loose package does not need a current carrier. The server marks the contract complete before paying, so each contract pays only once. If any check fails, nothing is awarded, and an active contract simply continues.

| Star | Earned by | Coins |
|---|---|---|
| 1 | Completing the delivery | 50 |
| 2 | Finishing within 1:30 (provisional) | +10 |
| 3 | Having no more than one package recovery | +10 |

**What the third star measures:** recoveries as defined in section 2.4. Ordinary drops, knocks and picking the package up again by hand never count, however often they happen. Pressing Return Package **does** count, because it has the same effect as an automatic recovery. Allowing one recovery means a single accident or stuck package does not cost the star.

Stars 2 and 3 are independent, so a slow, careful run can still earn a good result (§6.6). Coins are placeholders: they last only for the session and buy nothing.

### 2.6 Expected duration

These targets are provisional. The two-minute first run and the 1:30 star threshold **must** be adjusted using times recorded in real playtests.

| Run | Provisional target |
|---|---|
| Spawn to first pickup | Under 20 s |
| Clean run by a practiced player | About 1 minute |
| First run by a new player, with a few mistakes | About 2 minutes, and no more than 3 |

This is deliberately shorter than the 3–5 minute standard delivery (§4.4) because the first delivery should finish within 2–3 minutes of joining (§11.1).

## 3. Unresolved questions

### 3.1 Technical questions

These need testing in Roblox Studio later. None can be settled on paper.

| # | Question | How we will decide |
|---|---|---|
| 1 | Is soft-physics carrying fun and controllable, or is the rigid fallback better? | Compare both in a flat test room, including on a phone |
| 2 | Does carrying still feel good with network delay? | Repeat the test with simulated lag |
| 3 | Can a player and package ride the moving platform without sliding or jittering? | Test early. If not, simplify how the platform moves before considering a different obstacle |
| 4 | How hard must a hit be to knock the package loose? | Tune until drops feel deserved, not random |
| 5 | Does the held package block the camera on small screens? | Test on a real phone and adjust the hold position |
| 6 | Are the 5-stud gap and other distances fair while carrying? | Watch new players attempt them |
| 7 | How strictly can the server check position and travel time without rejecting laggy players or legitimate shortcuts? | Test with lag, shortcuts and faked requests |
| 8 | What should the first-run target and time-star threshold become? | Record times from new and practiced players, then adjust |

### 3.2 Open Phase 2 decision: multiplayer deliveries

Whether players share one delivery or each have their own is **not decided**, and this spec favors neither. Two-player tests of this prototype check only that movement, the package and obstacles stay synchronized. Any package setup used in those tests is temporary and sets no precedent.

## 4. Not in this version

Multiplayer delivery rules, co-op carrying, Fragile or Heavy packages, throwing, a delivery board, saving, XP, cosmetics, vehicles, shops, random events, a finished headquarters and final art.

## Requirements for the technical blueprint

The technical blueprint must include these.

- **Server-validated activation:** the server confirms each checkpoint activation, including that the player is at that checkpoint and carrying the active package.
- **Independent checkpoints:** any checkpoint can activate whether or not earlier ones were skipped.
- **No effect on completion:** checkpoint state is never used to accept or reject a delivery.
- **Shortcut-safe checks:** cheat checks may question impossible movement, such as teleporting, but never the route a player chose.

These replace the sequential checkpoint requirement recorded when version 0.2 was approved.

## Change log

| Version | Date | Changes |
|---|---|---|
| 0.1 | 23 December 2026 | First draft |
| 0.2 | 23 December 2026 | Solo focus, with multiplayer deliveries left open for Phase 2; recoveries and the third star defined; checkpoint feedback added; server delivery checks added; timing marked provisional |
| 0.2 (approved) | 23 December 2026 | Approved as the first playable delivery design baseline. Design contents unchanged; sequential checkpoint requirement recorded for the technical blueprint |
| 0.3 | 23 December 2026 | At the project owner's direction, checkpoints became optional recovery aids and shortcuts are allowed. This replaces the sequential checkpoint requirement. Defined which checkpoint is used for recovery when some are skipped. No other approved decisions changed |
| 0.4 | 23 December 2026 | Recovery-point definition from version 0.3 confirmed. Water clarified as a hazard and natural boundary, not an ordinary shortcut. Recovery rules unchanged |
