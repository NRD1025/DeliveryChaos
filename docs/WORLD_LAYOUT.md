# World Layout: Headquarters and Starter Island

**Status:** Approved (planning only) | **Version:** 0.3 | **Date:** 23 December 2026
**Follows:** [MASTER_PLAN.md](MASTER_PLAN.md) and the approved [FIRST_DELIVERY_SPEC.md](FIRST_DELIVERY_SPEC.md). If they conflict with this document, they win.

![Top-down map of the headquarters and Starter Island](world-layout.svg)

The main map is to scale: one unit is one stud. North is up. The three close-ups at the bottom right are enlarged and not to scale. The red line is the suggested route, not a required one.

## 1. Confirmed decisions

- One Roblox place holds both the headquarters and Starter Island (§5.4).
- The headquarters is the shared social center and should feel worth visiting (§2.3, §5.1).
- Starter Island is a bright coastal town (§5.3).
- The route, section lengths, three obstacles, three checkpoints and lighthouse destination come from the approved delivery spec.
- **Checkpoints are optional recovery aids (Approved).** Players can skip any or all of them, and skipping never prevents a delivery. The server still validates each activation.
- **Shortcuts and unconventional routes are allowed (Approved).** Reaching the delivery zone with the correct active package completes the delivery.
- **Water is a hazard and a natural boundary (Approved).** Shortcuts can cross land and go around obstacles, but water is not an ordinary shortcut. Entering it triggers the recovery rules, and its edge must be visually clear.
- Phase 1 builds the Courier Depot and the Starter Island delivery route. Phase 3 builds the headquarters, Social Plaza, Delivery Board and footbridge (Approved).
- The first playable prototype does not depend on the headquarters or any reserved facility (Approved).
- Future facilities are reserved space only and add nothing to the MVP scope (Approved).

## 2. Proposed layout

The overall world design is approved. Detailed sizes and placements are starting values for the greybox.

### 2.1 Overall arrangement

- **Two small islands joined by a footbridge.** The headquarters is to the west and Starter Island to the east. Players can walk between them, so the MVP needs no travel system.
- **The route folds around a bay.** The destination ends up near the start, so the lighthouse is visible from the depot and the whole course fits in a compact area.
- **Water shapes the suggested route.** The bay sits between the two halves, and the moving platform is the intended crossing. Falling in the water still returns the player to their recovery point, as the approved spec says. Shortcuts across land and around obstacles are allowed; swimming or wading across is not.

### 2.2 Headquarters (about 122 x 155 studs)

| Key | Facility | When | Placement |
|---|---|---|---|
| A | Courier HQ building | First HQ version (Phase 3) | North side, as the landmark behind the plaza |
| B | Delivery Board | First HQ version (Phase 3) | Beside the path from spawn to the bridge, so players pass it naturally |
| C | Social Plaza and spawn | First HQ version (Phase 3) | Center. Players spawn facing the board, the bridge and Starter Island |
| D | Customization Shop | Reserved; a small version if time permits (§12.1) | West side, off the main path |
| E | Leaderboards | Reserved | West side, visible but not the first thing new players see |
| F | Vehicle Garage | Reserved | Southwest, with open space around it |
| G | Event Area | Reserved | South, open to the plaza |
| H | Training Corner | Reserved, optional | Southeast, near the bridge |
| I | Island Travel Terminal | Reserved | South pier. Its form depends on the island travel decision |

Reserved spaces stay as open ground until they are needed, not as empty or locked buildings.

### 2.3 Starter Island

| Area | Clear width | Height above water | Layout notes |
|---|---|---|---|
| Courier Depot | 40 | 6 | Spawn is 30 studs from the package. The player faces southeast, with the package ahead and the lighthouse in view behind it to the right |
| Street | 24 | 6 | Low buildings on the north side only, keeping the lighthouse view open |
| Gap | 16 | 6 | The ditch spans the full width of the land, so the gap is met on the suggested route. Its exit ramp leads back to the near side |
| Harbour path | 16 | 6 | Curves south, revealing the platform before the player arrives |
| Platform crossing | 16 | 6 | A 40-stud water crossing with a 10-stud landing at each end |
| Market lane | 14, or 10 beside stalls | 6 | Stalls are solid and simple. One corner turns west |
| Sweeping bar | 16 | 6 | A waiting area before the bar shows its full swing |
| Slope and door | 16, then a 12 x 12 flat door area | 6 rising to 20 | Gentle climb. The door area is flat so a loose package can settle inside |

**Lighthouse:** about 80 studs tall, so it stands above everything else on the island.

**Edges:** low walls or railings line the route to prevent accidental falls, except where falling is part of an obstacle. They are not meant to block shortcuts.

**Water boundary:** the approved requirement is that players can clearly see where water begins. Proposed treatment: a bright foam line along every shore, a visible drop from the land to the water, darker water away from the edge, and floating buoys beside the platform crossing. The foam, drop and buoys mean it does not rely on color alone.

### 2.4 Checkpoint placement

- Each gate spans the path on the suggested route, so most players activate it naturally. It is an open archway, never a barrier.
- Players can pass around a gate or skip it. The only effect is that their recovery point does not move forward.
- Checkpoints can be activated in any combination. Skipping one does not stop a later one from working.
- Each return point is on flat ground at least 10 studs from a hazard, with room for the player and package.
- The detailed rules are in section 2.4 of the delivery spec.

### 2.5 Walking times

Based on the spec's assumed speeds: 16 studs per second normally and 14 while carrying. Real times come from playtests.

| Trip | Distance | Time |
|---|---|---|
| Depot spawn to package | 30 | About 2 s |
| Headquarters spawn to package, using the bridge | 160 | About 10 s |
| Package to lighthouse door, walking only | 660 | About 47 s, before waiting for obstacles |

Both spawn points fit the spec's target of picking up the package within 20 seconds.

### 2.6 What gets built when

| Stage | Areas |
|---|---|
| Phase 0 greybox and Phase 1 prototype | Courier Depot and the Starter Island route: obstacles, checkpoints and lighthouse in basic shapes. Players spawn at the depot, and picking up the package starts the delivery. Nothing from the headquarters is needed |
| Phase 3 | Headquarters building, Delivery Board, Social Plaza and footbridge. New players then spawn at the headquarters |
| Later, if justified | Reserved headquarters areas and further routes |

### 2.7 Readability and performance

- Each area has its own silhouette: striped lighthouse, harbour cranes and market awnings. Recognition does not depend on color alone.
- No loose physics packages are kept in the headquarters, so a crowded plaza does not add physics load (§13.5).
- Tall or detailed scenery stays out of the line of sight between the depot and lighthouse.

## 3. Open questions

| # | Question | Current handling |
|---|---|---|
| 1 | How will players travel to future islands? (§18, item 7) | Open. The footbridge serves Starter Island only and does not decide this |
| 2 | Are later missions continuous or loaded separately? (§18, item 5) | Open. Only the first route is continuous within the island |
| 3 | What is the final art style? (§18, item 2) | Open. The greybox uses basic shapes |
| 4 | Where do additional MVP routes go? | Open. Decide after the first route is playtested |
| 5 | Will the lighthouse stay visible on low graphics settings and small screens? | Test in Studio on a phone |
| 6 | Do the path widths feel right with the camera and a carried package? | Test in the greybox |

## Change log

| Version | Date | Changes |
|---|---|---|
| 0.1 | 23 December 2026 | First draft |
| 0.2 | 23 December 2026 | Checkpoints changed to optional recovery aids, replacing the earlier sequential activation rule and the proposal that all three be required for completion. Shortcuts allowed. Map redrawn with clearer obstacles, landings and gates, plus close-ups; route, scale and dimensions unchanged. Phase 1 and Phase 3 contents stated explicitly |
| 0.2 (approved) | 23 December 2026 | Approved, together with the revised map |
| 0.3 | 23 December 2026 | Water clarified at approval as a hazard and natural boundary that is not an ordinary shortcut; visible water edge required. Layout and map unchanged |
