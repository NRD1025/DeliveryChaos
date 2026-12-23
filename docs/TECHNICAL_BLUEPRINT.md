# Technical Blueprint: First Playable Delivery

**Status:** Revised draft after full technical review; not approved, not implemented, not tested | **Version:** 0.3 | **Date:** 23 December 2026
**Follows:** [MASTER_PLAN.md](MASTER_PLAN.md), [FIRST_DELIVERY_SPEC.md](FIRST_DELIVERY_SPEC.md) 0.4 and [WORLD_LAYOUT.md](WORLD_LAYOUT.md) 0.3. If they conflict with this document, they win.

This describes how the first delivery will work. It contains no scripts, and nothing here has been tested in Studio.

## 1. Confirmed requirements

- The server validates completion, package state, checkpoints and rewards (§13.4, spec 2.5).
- Completion needs the correct active package, the correct zone and a valid contract. Loose packages count.
- Checkpoints are optional, independent and server-validated. They never affect completion.
- Shortcuts across land and around obstacles are allowed. Water triggers recovery.
- Content is data-driven where practical (§13.3). Mobile comes first (§13.7).
- Soft-physics carrying is tried first, with a rigid hold as the fallback.
- Solo play is the focus. Shared or individual multiplayer deliveries stay undecided until Phase 2.
- Nothing depends on the headquarters. Progress and coins are not saved.
- Workflow later: Studio, Script Sync, VS Code and Git.

Everything from section 2 onward is **proposed**.

## 2. Structure

| Server service | Responsible for |
|---|---|
| **ContractService** | Starting, tracking, completing and ending a delivery; the timer; delivery checks |
| **PackageService** | Who holds the package, pickup, drop, knock-loose and network ownership |
| **RecoveryService** | Checkpoints, water, out-of-bounds, Return Package and the recovery count |
| **ObstacleService** | Moving platform and sweeping bar |
| **RewardService** | Stars and session-only coins |

| Client controller | Responsible for |
|---|---|
| **InputController** | Touch, keyboard and controller actions |
| **CarryController** | Carry feel, prompts and pickup feedback |
| **ObjectiveController** | Markers, package status and checkpoint feedback |
| **ResultsController** | Results screen and Deliver again |

RecoveryService is new compared with the four services outlined earlier. It gives checkpoints, water and resets one home, so recoveries are counted in one place.

**One owner for each kind of data:** only PackageService changes package state, only ContractService changes contract state, only RecoveryService changes the recovery count and checkpoints, and only RewardService changes coins. Services ask each other for changes instead of making them directly.

**Who decides what:**

| Topic | Server | Player's device |
|---|---|---|
| Contract, holder, checkpoints, recoveries, rewards | Decides | Displays |
| Timer | Official time | Displays an estimate |
| Character movement and the package while CARRIED | Watches for impossible movement | Simulates, so it feels responsive |
| The package at all other times | Simulates | Displays |
| Camera, sound, prompts, effects | None | Decides |

## 3. Contract states

```
READY --first valid pickup--> ACTIVE --all checks pass--> COMPLETED
  |                              |
  +--------player leaves---------+----------------------> ENDED (no reward)
```

- Each run gets a new contract ID, and the active package carries that ID. Packages from earlier runs can therefore never complete a new one.
- A contract records its ID, state, participant, package, start time, activated checkpoints and recovery count.
- COMPLETED and ENDED are final. **Deliver again** creates a new READY contract, clears the checkpoints and returns the player to the depot.

## 4. Package states

**Labels used in this document:** **[Doc]** is documented by Roblox, with the source number from section 16. **[View]** is our interpretation, not a Roblox guarantee. **[Test]** must be checked in Studio. **[Limit]** is a known limitation. Anything unlabelled is a design proposal.

### 4.1 States

| State | Meaning | Who simulates it | Can change to |
|---|---|---|---|
| **FREE** | Not held. *Parked* (anchored) at the depot or a recovery point, or *loose* (unanchored) after a drop or knock | Server | CARRIED, RECOVERING, or DELIVERED if loose |
| **CARRIED** | Recorded as held by one player. *Attaching* until it reaches the player, then *held* | The carrier's device | FREE (loose), RECOVERING, DELIVERED |
| **RECOVERING** | Being moved back by the game, including the 2 s wait | Server; anchored | FREE (parked) |
| **DELIVERED** | Accepted by the server | Server; anchored | None; removed when the next run starts |

There are four states. Parked/loose and attaching/held are details within a state, not extra states. Anchored parts always belong to the server [Doc 1], so a parked package cannot be claimed or pushed.

**Only PackageService changes a package's state.** Other services ask it to. It refuses any change not listed above.

### 4.2 One holder at a time

- The server keeps one holder entry per package. Network ownership is **not** proof of who holds it.
- The server checks and records a pickup in one step with nothing that waits in between, so a second request finds the package already CARRIED [View].
- Each pickup gets a **hold number, used only inside the server**. Delayed server work, such as the 2 s recovery wait, checks it before acting so that it cannot affect a newer hold. It also makes logs easier to follow.
- Players do not send the hold number. RemoteEvent messages from one player arrive in the order sent, even across different events [Doc 11], so an old drop cannot arrive after a newer pickup. The holder check covers messages from anyone else.

### 4.3 Validating requests

**Pickup is accepted only if:**
1. The package is FREE and belongs to a READY or ACTIVE contract.
2. The player is alive, not being recovered, not already carrying, and allowed to use that contract.
3. The player is within 8 studs, plus a lag allowance of about 2 studs [Test], using positions the server already has.
4. At least 0.5 s has passed since it was knocked loose, on the server's clock.

The player's position comes from their own device, so the range check stops mistakes and simple cheats, not a teleporting cheater [Limit].

**Drop is accepted only if** the sender is the recorded holder. The message carries no position or speed.

### 4.4 Attaching: the first second after pickup

A package may start up to about 13 studs from its hold point: 8 studs of range, 2 of allowance and about 3 because the hold point is in front of the player. It therefore needs time to arrive.

Attaching ends as soon as the package is within 6 studs of the hold point. If that has not happened after 1 s, the server releases it as an ordinary drop.

| Check | While attaching | While held |
|---|---|---|
| Release if over 6 studs away for 0.3 s | **Suspended** | Active |
| Release at once if over 14 studs away | Active | Active |
| Holder alive and connected; valid position; water; map limits | Active | Active |
| Drop request accepted | Yes | Yes |
| Can activate a checkpoint or complete a delivery | **No** | Yes |

Only the first check is suspended. Without the outer limit and the last row, a cheater could pick up the package and place it straight in the delivery zone.

### 4.5 Releasing the package

| Cause | Treated as | Sideways limit | Upward limit | Re-pickup delay |
|---|---|---|---|---|
| Drop button, character reset, failed attach | Ordinary drop | 16 studs/s | 0 | None |
| Hard hit, or snagged beyond 6 studs for 0.3 s | Knocked loose | 20 studs/s | 15 studs/s | 0.5 s |

- An ordinary drop also stops spinning. It can slide a little if the player was running, but cannot be tossed, even in mid-jump.
- At the knocked-loose limits, a package held 3 studs up travels about 5 studs through the air by calculation.
- Falling speed is limited to 60 studs/s in both cases, so a faked release cannot slam the package down and make it bounce.
- If the package is more than 14 studs from its hold point, it returns to its **last valid position**: the last place the server saw it within 6 studs, or where it was picked up. The event is logged.

### 4.6 Knock-loose reports

Detailed collision data exists only on the device simulating the part and is not replicated [Doc 5]. The server cannot confirm how hard a carried package was hit, so **a report is a request to let go, never proof of a collision.**

| The server can check | The server cannot check |
|---|---|
| The sender is the holder | That a hit happened |
| How often reports arrive | How hard it was |
| Roughly how near the bar or scenery was, for the log only | That an unreported hit was hidden |

- **What a false report gains:** at most the small knocked-loose movement above, with a 0.5 s delay. It cannot affect the contract, stars or coins directly.
- **What hiding a hit gains:** the cheater keeps their grip past the sweeping bar. We accept this in the prototype [Limit]. The 6-stud check still catches a package that is left behind.

### 4.7 Other server backstops

| Situation | Server response |
|---|---|
| Position or speed is not a valid number, or the package is outside the map | Take control and treat it as "leaves the map" (section 6). Invalid numbers slip through ordinary comparisons [Doc 12], so this check runs first |
| The engine removed the package for falling too far [Doc 9] | Recreate it and treat it as "leaves the map" |
| Character resets | Ordinary drop. The package is never stored inside the character, so it is not deleted with it |
| Player disconnects | Clear the holder, take control, end the contract and reset the package to the depot |
| Two events at nearly the same time | The first one handled changes the state; the other is refused |

## 5. Carrying and physics

### 5.1 Ownership options considered

| Option | Feel | Security | Verdict |
|---|---|---|---|
| **A. Carrier keeps ownership after release, then automatic** (version 0.1) | Smoothest release | Weak. A cheater could steer a loose package to the door [View]. Automatic ownership can then pass to nearby players [Doc 1] | Rejected |
| **B. Server always owns the package** | Likely delayed or jittery while carrying [Doc 1]. It also conflicts with a soft hold (section 5.2) | Strongest for the package, but the carrier's own movement is still client-controlled | Rejected for carrying |
| **C. Carrier owns it only while CARRIED; the server owns it otherwise** | Responsive carrying; a small hitch is possible on release [Test] | Limits client control to the hold itself | **Recommended** |
| **D. Server Authority for the whole game** | Responsive through prediction, with occasional corrections [Doc 4] | Strongest overall | Not now. It changes how movement, carrying and input must be built. Revisit in Phase 2 |

### 5.2 Changing ownership safely

Parts linked by constraints form one mechanism [Doc 7]. Roblox describes mechanisms as sharing network ownership [Doc 13], and setting the owner of one part sets it for the rest [Doc 1]. So while the package is attached, its ownership and the character's are tied together.

**Rule: only change ownership while the package is detached from the character.**

| Step | What the server does, in order |
|---|---|
| **Pickup** | Validate and record the holder; turn off collision with the carrier; unanchor; give the carrier ownership; **then attach the hold** |
| **Carrying** | Run the section 4.4 checks about 10 times a second |
| **Release** | Record FREE; **detach the hold**; take ownership; apply the section 4.5 limits; restore collision with the carrier once they are apart |
| **Recovery** | Record RECOVERING; detach if held; take ownership; stop all motion; anchor; wait if required; move; mark FREE (parked) |
| **Delivery** | Record DELIVERED; detach if held; anchor |

- **How sure we are:** the documentation supports the reason for this rule, but does not say what happens to the character's ownership at the moment of detaching. The test must confirm the character stays under its player's control [Test].
- **Set ownership after every unanchor.** An anchored part that stands alone returns to automatic ownership when unanchored [Doc 1].
- **Late updates:** Roblox does not document what happens to physics updates already on their way when ownership changes. The server repeats its limits on the next check after a release [Test].

### 5.3 Soft hold (try first)

An AlignPosition and an AlignOrientation constraint pull the package toward a hold point, with limited force.

- **Two attachments:** the first is on the package and the second is on the character's root part, not an animated hand, so walking animations do not shake it [View].
- **The package does not pull the player.** By default both constraints act only on the first attachment [Doc 6, Doc 17]. A snagged package therefore stretches away instead of dragging the player.
- **Pull at the center of mass.** Otherwise the pull also makes the package spin [Doc 6].
- **Enough force to lift it:** the limit must exceed the package's weight, with room to spare. Too little sags; too much jitters [Test].
- **Scenery and other players:** the package still collides with both. Contact with another player's character involves two devices and may push unpredictably, so it is checked in the two-player test [Test].

### 5.4 Rigid hold (fallback)

The package is welded to the character, with a cosmetic wobble. Welded parts act as a single rigid body [Doc 2].

- **Strengths:** no sway jitter, no stretching, nothing extra to simulate and much less room to move the package separately from the player.
- **Weaknesses:** scenery that hits the package pushes the player's whole body, and there is less physical comedy.
- **Setup risk:** the package must be massless, and must not become the main part of the combined body [Doc 3].
- **Knock-loose** relies on hit detection alone, because the hold cannot stretch.
- The ownership rule matters even more here, because the package and character become one body.

Both methods use the same states, messages, ownership steps and server checks. The 6-stud and 14-stud limits apply to both but should rarely trigger for the rigid hold.

### 5.5 Likely problems

| Problem | Soft hold | Rigid hold | Response |
|---|---|---|---|
| **Jitter** | Likely if the pull is too strong or the package too light | Unlikely | Tune force and responsiveness |
| **Snagging on scenery** | Package stretches away, then releases | Player gets stuck or shoved | Simple collision shapes and smooth stall edges |
| **Player pushed or flung** | Low while carrying; possible when collision returns after a drop | Possible against walls | Restore collision only once apart |
| **Pickup delay** | Waits for one trip to the server and back | Same | Show reaching and sound at once; attach only after approval |
| **Release delay and hitch** | May let go late, or jump slightly as the server takes over | Same | Measure with lag. If poor, test letting the carrier's device loosen its own view of the hold at once, before the server confirms |
| **Pushing a loose package** | May feel slow or jittery because the server simulates it | Same | Test; it affects both methods equally |
| **Mobile cost** | One extra moving object with constraints | Lower | Try adaptive timestepping, which Roblox recommends in most cases but not all [Doc 8]. Compare it with fixed on a real phone |

### 5.6 Choosing between them

Test both in the same flat room, with a few walls and a ramp, on a PC and a lower-powered phone. Repeat with about 100 ms and 200 ms of simulated delay. All limits are provisional.

| Measure | Target | Applies to |
|---|---|---|
| **Stability** | No flinging, stuck players or lost packages in 20 laps | Both |
| **Unfair drops** | No more than 1 unexplained drop in 10 laps | Both |
| **Steadiness** | Package stays within about 1 stud of its hold point while the player stands still | Soft |
| **Response** | Package visibly moves within 0.5 s of pressing pickup at 200 ms delay | Both |
| **Release** | No visible jump of more than about 1 stud on an ordinary drop at 100 ms delay | Both |
| **Player control** | The character stays under its player's control through 50 pickups and drops | Both |
| **Phone** | Holds 30 frames per second, with no lasting drop caused by carrying | Both |
| **Fun** | Most of at least 5 testers prefer it to the other hold and say they feel in control | Soft |

**Decision:** keep the soft hold if it meets every target. If it fails, allow one focused round of tuning and retest. If it still fails, use the rigid hold on all devices, provided it meets its own targets. If neither does, stop and review the design together.

### 5.7 Fixed and provisional values

**Fixed by approved decisions:** 8-stud pickup range, 0.5 s re-pickup delay, 14 studs/s carrying and 16 otherwise, no collision with the current carrier, no throwing.

**Provisional, all [Test]:**

| Value | Start at | Why |
|---|---|---|
| Lag allowance on pickup | 2 studs | About 0.15 s of walking |
| Attach time | 1 s | Lets the package cover about 13 studs |
| Hold distance | 6 studs for 0.3 s | About three server checks, so one late update does not cause a drop |
| Outer limit | 14 studs | Just above the farthest valid pickup |
| Release speeds | Section 4.5 | Keeps drops from becoming throws |

**Server Authority stays off** for the prototype. Using the Input Action System and instance streaming now keeps that switch open.

## 6. Checkpoints and recovery

**A checkpoint activates when the server confirms that:**
1. The contract is ACTIVE and this checkpoint is not already activated.
2. The player holds that contract's active package, and it has finished attaching (section 4.4).
3. The player is inside the checkpoint's area, according to the server.

There is no check on earlier checkpoints. The server then tells the player's device to show the flag, message and chime.

**Recovery point:** the activated checkpoint with the highest position number, or the depot if none is active. The number only ranks recovery points; it never limits activation.

**Water** is defined by marked water areas, checked by the server several times a second. The device can show the splash at once, but the server decides the recovery. The water is an ordinary see-through surface, not Terrain water. Roblox characters swim only in Terrain water [Doc 15], so there is no swimming to turn off.

| Trigger | Server action | Recoveries |
|---|---|---|
| Carrier enters water | Move player and package to the recovery point | +1 |
| Player enters water without the package | Move the player only | 0 |
| Loose package enters water or leaves the map | Mark it RECOVERING at once so it cannot be picked up, show it sinking, wait 2 s, then move it to the recovery point | +1 |
| Return Package pressed | Allowed only if the contract is ACTIVE and the package has been FREE for 10 s | +1 |
| Character reset | Release the package where it is; the player respawns at the recovery point | 0 |
| Player leaves | End the contract and reset the package to the depot | None |

**Counting once:** RecoveryService asks PackageService to change the package to RECOVERING, and adds 1 only if that change is accepted. A package already RECOVERING refuses further triggers, so one accident never counts twice.

**Protecting the player:** after moving a player, the server ignores water for them until it sees them at the recovery point. Position updates sent before the move could otherwise trigger a second recovery [View]. If they have not arrived after 3 s, the server moves them again without counting it. They cannot pick up a package until they arrive.

**Loading the area:** the server asks for the recovery point to load, waiting briefly at most. Roblox does not guarantee what will be loaded [Doc 14], so the move goes ahead regardless. After any wait, the server checks that the player, contract and package are still the same.

**Character reset:** the player's respawn point is kept matched to their recovery point, which Roblox supports directly [Doc 14].

Recovered packages arrive FREE, parked and beside the player's return spot.

## 7. Completing a delivery

The server checks the package's position about 10 times a second while the contract is ACTIVE.

1. The package is CARRIED or FREE and has the active contract's ID.
2. Its center is inside that contract's delivery zone for 0.5 s without a break.
3. A FREE package must be loose and under server control. A CARRIED package must have finished attaching and be within 6 studs of its hold point at every check.
4. Its position is a valid number and inside the map. This is checked before anything else.
5. The contract is still ACTIVE.
6. The contract is marked COMPLETED **before** any reward is given.
7. RewardService works out stars from official time and recovery count, then adds session coins.

Checkpoints and the route taken are not inputs to this process. Touch events may trigger effects but never completion. No message from a player can start, speed up or confirm a delivery.

Steps 6 and 7 run together with nothing that waits in between, so a delivery cannot pay twice.

## 8. Obstacles

| Obstacle | Approach | Fallback |
|---|---|---|
| **Gap** | Fixed scenery with a ramp | None needed |
| **Moving platform** | Physics-driven along a fixed track and kept under server ownership, so every player sees the same platform. A loose package on it is also server-owned. This extends Roblox's advice to give loose parts on a vehicle the same owner as the vehicle [Doc 1, View] | Slower movement or longer stops. If riding still jitters, research moving it on each device from a shared clock |
| **Sweeping bar** | Physics-driven swing at a constant, readable speed. The carrier's device detects hits on a carried package and asks the server to release it (section 4.6) | Slower swing or lighter push |

**Different owners on the platform and bar:** the player and a carried package are simulated on the player's device, while the platform and bar are simulated by the server. The device therefore sees them slightly late. Riders may jitter or slip, and the measured strength of a bar hit may be wrong or zero. We found no official guidance on this, and only weak forum evidence from differently built platforms. Both need early tests with lag [Test].

Obstacle ownership is set explicitly to the server, because automatic ownership can pass a nearby moving part to a player [Doc 1].

Moving obstacles run on a repeating cycle and use tags, so new copies need no new code.

## 9. Messages between player and server

| Direction | Message | Server's response |
|---|---|---|
| To server | Request pickup | Checks section 4 |
| To server | Request drop | Sender must be the holder |
| To server | Report knocked loose | Sender must be the holder; ends the hold only and is never treated as proof (section 4.6) |
| To server | Request Return Package | Checks section 6 |
| To server | Request new run | Current contract must be COMPLETED |
| To player | Contract, package or checkpoint changed | Not applicable |
| To player | Recovery started, delivery result, request refused | Not applicable |

Players never send positions, times, stars, coins or "I delivered it". The package in a request is matched against the server's own record, never trusted as sent.

**Rate limits:** each player can send a burst of about 10 requests, refilling at about 5 per second (provisional). Extra requests are ignored. Roblox's own limit is about 500 per second and delays the excess instead of dropping it [Doc 11], so it is not a substitute for ours.

## 10. Configuration

| Config | Contains |
|---|---|
| **Packages** | Size, weight, carry speed, hold method and force, knock-loose limits, release speed limits |
| **Contracts** | Package type, start, delivery zone, checkpoints with position numbers, star thresholds, coins |
| **Tuning** | Pickup range, delays, check rates, lag allowance, attach time, outer limit, rate limits, cheat-check limits |

All provisional values, including the 1:30 star, live here so playtest changes need no code edits.

## 11. Cheat protection

- **Enforced from the start:** holder, range, attach and distance limits, package ID, contract state, zone, cooldowns, release speed, valid positions, server control of loose packages and one reward per contract.
- **Logged only in the prototype:** impossible movement, such as a jump of more than 60 studs between checks that the game did not cause. Recoveries and respawns are excluded. Sideways movement is averaged over time, since Roblox warns that simple checks can flag players with unstable connections [Doc 10]. A flagged run is marked in the log so we can see how often this happens before enforcing anything.
- **Also logged:** a delivery faster than a straight line from the depot to the door would allow at 24 studs per second, or about 8 seconds. No shortcut can beat a straight line, so this does not flag shortcuts. Roblox suggests fastest-time checks as a signal, not proof [Doc 16].
- **Never used as evidence:** skipped checkpoints, the route taken or a merely fast time.

**Known limit [Limit]:** Roblox cannot verify physics on parts a player's device controls [Doc 1]. The server alone decides completion, but for a carried package it relies on positions that come from the carrier's device. A cheater could move themselves and a carried package to the door and pass the zone check. They could also use their character to shove a loose package. Package ownership cannot fix this, because the character itself is client-controlled. This is acceptable while coins are temporary, but must be resolved before rewards are saved in Phase 3.

## 12. Input, interface and streaming

- The Input Action System provides touch, keyboard and controller bindings for each action, and reports which device is in use so prompts match.
- One pick up / drop action changes with the package state. Return Package appears only when allowed.
- Buttons show a pressed state at once while waiting for the server.
- Instance streaming stays on. Only the package and lighthouse are always loaded, because Roblox intends that setting for rare cases [Doc 18]. The server checks the delivery zone itself, so the zone does not need it. Recovery points are requested before a move, but loading is not guaranteed (section 6).

## 13. Test checklist

| Area | Passes when |
|---|---|
| **Carry method** | The section 5.6 measures are met |
| **Pickup** | Two simultaneous requests never produce two holders or two packages; a pickup from the full 8 studs, facing away, is not dropped at once |
| **Attaching** | Placing the package in the delivery zone or a checkpoint during the first second does nothing except release it |
| **Delayed server work** | A recovery wait from an earlier hold never affects a newer one |
| **No throwing** | Drops while running, jumping, turning and riding the platform look set down, not tossed, and land within about 6 studs of the player |
| **Message flood** | Hundreds of requests per second change nothing and do not slow the game |
| **Ownership** | Studio's ownership display shows the carrier only while CARRIED and the server at all other times; the player's character never changes to server ownership on release |
| **Faked physics** | Extreme speeds, invalid positions and far-away releases never complete a delivery or lose the package |
| **Checkpoints** | Delivery succeeds with every combination of 0, 1, 2 or 3 activated; CP3 activates when CP1 and CP2 were skipped; going back never moves the recovery point back |
| **Shortcuts** | An unusual land route completes normally and is not flagged |
| **Water** | Every entry triggers the right recovery, counted once even at 200 ms delay; swimming across is impossible |
| **Third star** | Repeated drops and manual pickups count 0; Return Package counts 1 |
| **Delivery** | Carried and loose packages both work; a wrong package, zone or contract state never does; rewards are paid once |
| **Leaving and reset** | Neither loses the package nor blocks the next run, including in the moment of pickup or recovery |
| **Performance** | Playable on a real lower-powered phone with no lasting stutter |

Every important event is written to a simple server log with contract ID and time. This also prepares for later analytics (§14.1).

## 14. Open questions

| # | Question | When it is settled |
|---|---|---|
| 1 | Soft or rigid carrying? | Carry test, the first task in Studio |
| 2 | Is the hitch noticeable when the server takes over a released package, and is a short fixed delay needed? | Carry test with simulated lag |
| 3 | Can players and packages ride the platform smoothly with lag? | Early obstacle test |
| 4 | How deep is the ditch? The approved documents say only "shallow". Proposed: 5 studs, which stays above water level and lets players jump out | Your decision, or the greybox |
| 5 | How should impossible movement be handled once rewards are saved? | Before Phase 3 |
| 6 | Should Server Authority be used? | Phase 2 |
| 7 | Do players share one delivery or have their own? | Phase 2. The contract record is not designed around either answer |
| 8 | Does changing ownership only while detached keep the character under its player's control? | Carry test, using the ownership and mechanism displays |
| 9 | Does a server-owned loose package feel acceptable when players walk into it? | Carry test |
| 10 | Can hits from the server-controlled bar be measured on the player's device, including slower phones, and at what strength should the hold break? | Carry test, then the sweeping bar |
| 11 | Are the provisional values in section 5.7 suitable? | Carry test and playtests |
| 12 | Should Return Package be hidden while the package is already parked at a recovery point? Pressing it there would cost a recovery for nothing. The approved spec does not cover this | Your decision; nothing has been changed |

## 15. Build order once planning is finished

1. Project setup and script syncing.
2. Carry test in a flat room, comparing the soft and rigid holds. Include a simple moving platform and swinging bar, since both affect the choice.
3. Package states and pickup rules.
4. Greybox route with water and recovery.
5. Contract, delivery checks and results.
6. Checkpoints, then obstacles one at a time.
7. Lag, phone, two-player and faked-request tests.
8. Playtest with people who have not seen the plan.

If carrying is not fun at step 2, stop and fix it before building further.

## 16. Roblox sources checked

Checked on 23 December 2026.

**Official documentation**
- **Doc 1:** [Network ownership](https://create.roblox.com/docs/physics/network-ownership)
- **Doc 2:** [Assemblies](https://create.roblox.com/docs/physics/assemblies)
- **Doc 3:** [BasePart reference](https://create.roblox.com/docs/reference/engine/classes/BasePart), for massless parts
- **Doc 4:** [Server authority model](https://create.roblox.com/docs/projects/server-authority)
- **Doc 5:** [Collisions](https://create.roblox.com/docs/workspace/collisions), for collision summaries
- **Doc 6:** [AlignPosition](https://create.roblox.com/docs/reference/engine/classes/AlignPosition)
- **Doc 7:** [Sleep system](https://create.roblox.com/docs/physics/sleep-system), for how constraints form mechanisms
- **Doc 8:** [Adaptive timestepping](https://create.roblox.com/docs/physics/adaptive-timestepping)
- **Doc 9:** [Workspace reference](https://create.roblox.com/docs/reference/engine/classes/Workspace), for the fall height limit
- **Doc 10:** [Network ownership, movement validation and physics security](https://create.roblox.com/docs/scripting/security/network-ownership) and [Security tactics](https://create.roblox.com/docs/scripting/security/security-tactics)
- **Doc 11:** [Remote events and callbacks](https://create.roblox.com/docs/scripting/events/remote) for ordering, and [RemoteEvent](https://create.roblox.com/docs/reference/engine/classes/RemoteEvent) for limits
- **Doc 12:** [Securing the client-server boundary](https://create.roblox.com/docs/scripting/security/client-server-boundary)
- **Doc 13:** [Mover constraints](https://create.roblox.com/docs/physics/mover-constraints), for how mechanisms are described
- **Doc 14:** [Player](https://create.roblox.com/docs/reference/engine/classes/Player), for loading requests and respawn location
- **Doc 15:** [HumanoidStateType](https://create.roblox.com/docs/reference/engine/enums/HumanoidStateType), for swimming
- **Doc 16:** [Server-side detection](https://create.roblox.com/docs/scripting/security/server-side-detection)
- **Doc 17:** [AlignOrientation](https://create.roblox.com/docs/reference/engine/classes/AlignOrientation)
- **Doc 18:** [Instance streaming](https://create.roblox.com/docs/workspace/streaming)
- [Input Action System](https://create.roblox.com/docs/input/input-action-system)

**Official announcements:** [Server Authority release](https://devforum.roblox.com/t/full-release-ship-fair-and-competitive-games-with-server-authority/4727993) and [Script Sync release](https://devforum.roblox.com/t/full-release-studio-script-sync/4688454). 

**Where Roblox's sources disagree or stay silent**
- The security page still calls Server Authority a beta; the July 2026 announcement says it is fully released.
- The Server Authority page says Tools are not fully supported; the announcement says they are.
- Unanchoring a lone part returns it to automatic ownership, but unanchoring one part of a larger mechanism restores its earlier owner. We set ownership explicitly either way.
- We found nothing on a character's ownership at the moment of detaching, or on physics updates already in transit when ownership changes.

No official guidance was found on characters riding physics-driven platforms, so that approach is an assumption to test.

## Change log

| Version | Date | Changes |
|---|---|---|
| 0.1 | 23 December 2026 | First draft |
| 0.2 | 23 December 2026 | Sections 4 and 5 rewritten after an ownership and carrying review. The server now owns the package whenever it is not carried, replacing lingering and automatic ownership. Added hold IDs, parked and loose physics, server backstops, a pickup grace period, a release speed limit and measurable carry tests. Related updates in sections 2, 6 to 11 and 13 to 16. Confirmed gameplay decisions unchanged |
| 0.3 | 23 December 2026 | Full review of version 0.2. **Fixed:** a gap that let a cheater deliver during the pickup grace period; release speeds that allowed a throw of about 12 studs; the 16-stud correction, now a 14-stud limit that returns the package to its last valid position. **Simplified:** players no longer send hold IDs; substates folded into four states; fewer always-loaded objects. **Clarified:** what the grace period suspends, ownership order, knock-loose limits, recovery counting, rate limits and rigid-hold targets. Affects sections 2 to 16. No approved gameplay decision changed |
