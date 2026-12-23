# Technical Blueprint: First Playable Delivery

**Status:** Revised technical proposal after final clarification; awaiting approval; not implemented; not tested. | **Version:** 0.5 | **Date:** 23 December 2026
**Follows:** [MASTER_PLAN.md](MASTER_PLAN.md), [FIRST_DELIVERY_SPEC.md](FIRST_DELIVERY_SPEC.md) 0.4 and [WORLD_LAYOUT.md](WORLD_LAYOUT.md) 0.3. If they conflict with this document, they win.

This describes how the first delivery will work. It contains no scripts, and nothing here has been tested in Studio.

**Decision status**

| Status | What it covers now |
|---|---|
| **CONFIRMED** | The approved gameplay decisions in section 1 |
| **PROPOSED** | All technical architecture from section 2 onward |
| **UNRESOLVED** | The questions in section 14 |
| **IMPLEMENTED** | Nothing |
| **TESTED** | Nothing |

## 1. Confirmed requirements

- The server validates completion, package state, checkpoints and rewards (§13.4, spec 2.5).
- Completion needs the correct active package, the correct zone and a valid contract. Loose packages count.
- Checkpoints are optional, independent and server-validated. They never affect completion.
- Shortcuts across land and around obstacles are allowed. Water triggers recovery.
- Content is data-driven where practical (§13.3). Mobile comes first (§13.7).
- One Standard package, one Starter Island route and three obstacles: gap, moving platform and sweeping bar.
- Dropping the package does not end the delivery. There is no throwing.
- Soft-physics carrying is tried first, with a rigid hold as the fallback.
- Solo play is the focus. Two-player tests only check networking and synchronization. Shared or individual multiplayer deliveries stay undecided until Phase 2.
- Nothing depends on the headquarters. Progress and coins are not saved.
- Workflow later: Studio, Script Sync, VS Code and Git.

These are **CONFIRMED**. Everything from section 2 onward is **PROPOSED** and awaits approval.

## 2. Structure

| Server service | Responsible for |
|---|---|
| **ContractService** | Starting, tracking, completing and ending a delivery; the timer; delivery checks |
| **PackageService** | Who holds the package, pickup, drop, knock-loose and network ownership |
| **RecoveryService** | Checkpoints, water, out-of-bounds, Return Package, the recovery count, and loading characters at the right spawn |
| **ObstacleService** | Moving platform and sweeping bar |
| **RewardService** | Stars and session-only coins |

| Client controller | Responsible for |
|---|---|
| **InputController** | Touch, keyboard and controller actions |
| **CarryController** | Carry feel, prompts and pickup feedback |
| **ObjectiveController** | Markers, package status and checkpoint feedback |
| **ResultsController** | Results screen and Deliver again |

RecoveryService is new compared with the four services outlined earlier. It gives checkpoints, water and resets one home, so recoveries are counted in one place.

**One owner for each kind of data:** only PackageService changes package state, only ContractService changes contract state, only RecoveryService changes the recovery count and checkpoints, and only RewardService changes coins. Services ask each other for changes instead of making them directly. These requests never wait partway through a change (section 4.2).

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

- Each run gets a new contract ID, and the active package carries that ID. Packages from earlier runs can therefore never complete a new one. Any delayed work from an earlier run checks this ID and stops.
- A contract records its ID, state, participant, package, start time, activated checkpoints and recovery count.
- COMPLETED and ENDED are final. **Deliver again** creates a new READY contract, clears the checkpoints, sets the respawn point to the depot and returns the player there. A repeated press is refused, because the new contract is READY, not COMPLETED.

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

### 4.2 One holder, and safe updates

The server keeps one holder entry per package. Network ownership is **not** proof of who holds it.

**What Roblox guarantees about messages**
- RemoteEvent messages arrive reliably and in the order sent, even across different RemoteEvents. This applies only to one connection in one direction [Doc 11].
- There is no promised order between two players, or between messages going to and from the server.
- The order covers when each handler **starts**, not when it finishes. If a handler waits, the next message can be handled before the first one resumes [Doc 11].

So message order alone does not protect the package. These rules do:

1. **Check and change without waiting.** From the first check to the last state change, the server calls nothing that waits. That includes timed waits, waiting for objects, loading requests and character loading. A second request then finds the finished result, never a half-made change [View].
2. **Read the current state on arrival.** Event handlers may run slightly after the event itself [Doc 22], so a handler never assumes that the world still looks as it did when the event happened.
3. **After any wait, check again.** Delayed work notes what it expects before waiting. If anything differs afterward, it stops and changes nothing.
4. **Never depend on which handler finishes first.**

**What delayed work checks**

| Value | Changes when | Protects against |
|---|---|---|
| **Contract ID** | Each new run | Old work affecting a new delivery |
| **Package version** | Every accepted change of package state or holder | A timer from an earlier drop, hold or recovery acting on a newer one |
| **Player recovery number** | Each time a player is recovered, resets, or gets a new character | An old recovery moving or releasing a newer character |

The package version replaces the hold number from version 0.3, because it also covers recoveries and drops. All three values are created and compared only by the server. Players are never asked to send them as proof of anything.

**Stale requests from players:** a request to pick up or return a package names the package. The server refuses it unless that package belongs to the sender's current contract. Drop and knocked-loose requests are refused unless the sender is the current holder. Pick up and drop are separate messages, never one "toggle", so a double press cannot do the opposite of what the player meant.

### 4.3 Validating requests

**Pickup is accepted only if:**
1. The package is FREE and belongs to the sender's current contract, which is READY or ACTIVE.
2. The player is alive, not being recovered and not already carrying.
3. The player is within 8 studs, plus a lag allowance of about 2 studs [Test], using positions the server already has.
4. At least 0.5 s has passed since it was knocked loose, on the server's clock.

The player's position comes from their own device, so the range check stops mistakes and simple cheats, not a teleporting cheater [Limit].

**Drop is accepted only if** the sender is the recorded holder. The message carries no position or speed.

### 4.4 Carry distance limits

**While attaching.** A package may start up to about 13 studs from its hold point: 8 studs of range, 2 of allowance and about 3 because the hold point is in front of the player. Attaching ends as soon as the package is within 6 studs of the hold point. If that has not happened after 1 s, the server releases it as an ordinary drop.

| Check | While attaching | While held |
|---|---|---|
| Release if over 6 studs away for 0.3 s | **Suspended** | Active |
| Release at once if over 14 studs away | Active | Active |
| Holder alive and connected; valid position; water; map limits | Active | Active |
| Drop request accepted | Yes | Yes |
| Can activate a checkpoint or complete a delivery | **No** | Yes |

Only the first check is suspended. Without the outer limit and the last row, a cheater could pick up the package and place it straight in the delivery zone.

**Where the 14-stud limit applies**

| Situation | Does the 14-stud limit apply? | What happens |
|---|---|---|
| **Attaching** | Yes | Over the limit: release and correct |
| **Held** | Yes | Over the limit: release and correct |
| **Ordinary release** | Once, at the moment of release | Within the limit: dropped where it is. Over it: corrected |
| **Knock-loose release** | Once, at the moment of release | Same |
| **Loose package** | **No** | It may roll, slide or be pushed any distance. Only water, map limits, valid-number checks and Return Package apply |
| **Recovery** | **No** | The server moves the package itself |

A loose package is therefore never pulled back for being far from a player, and can still slide in and complete a delivery.

**The correction.** The package is placed at its **last valid position** with no movement. It is then an ordinary loose package. This does not count as a recovery, and the event is logged.

- **Recorded:** at pickup, using the package's own position. While held, it is updated at each server check where the package is within 6 studs of the hold point, has a valid position, is inside the map and is not in water. It is not updated while attaching.
- **Used:** only when a hold ends with the package over 14 studs away.
- **Cleared:** when the hold ends. It is never used on a package that is already loose.
- **Delivery timer:** a correction restarts the 0.5 s delivery check, so it cannot finish a delivery by itself.

**Two things to test**
- **A fair pickup could exceed 14 studs.** A player who picks up at full range while running away moves about 3 more studs before the package responds, at 200 ms of round-trip delay. By calculation, that could briefly exceed the limit. The value stays at 14 until the carry test shows whether it needs more room [Test].
- **The last valid position may be above the moving platform's path.** The package could then fall into the water and count as a recovery. This should be rare. Log it and see [Test].

### 4.5 Releasing the package

| | **Ordinary drop** | **Knocked loose** |
|---|---|---|
| **Causes** | Drop button, character reset, failed attach, over 14 studs away | Hard hit, or snagged beyond 6 studs for 0.3 s |
| **Meaning** | The player sets it down | The world takes it from the player |
| **Movement kept** | Its own current sideways movement, up to 16 studs/s | Its own current movement, including from the hit, up to 20 studs/s sideways |
| **Upward limit** | 0 | 15 studs/s |
| **Falling limit** | 60 studs/s | 60 studs/s |
| **Spin** | Stopped | Limited to about 12 radians/s, or two turns a second [Test] |
| **Re-pickup delay** | None | 0.5 s |

The server never adds a push. It only reduces speeds that are too high, once at release and once more at the next check in case a late update arrives. After that the loose package moves freely.

**Does a drop inherit the player's speed?** Yes, indirectly. The package keeps its own speed, which is normally close to the player's 14 studs/s. The limits are measured against the world, not the player, so a package dropped on the moving platform also keeps the platform's movement of about 8 studs/s.

**Do these limits prevent throwing?** They prevent a deliberate toss: no upward speed, and sideways speed no higher than walking. They do not remove momentum, so a package dropped mid-jump still travels forward. The table uses Roblox's default gravity and jump height, with the package held 3 studs up. These are calculations, not test results.

| Release | Distance to first landing | Slide after landing, if friction is 0.3 to 0.5 |
|---|---|---|
| Drop while running at 14 | 2.4 studs | 1.0 to 1.7 |
| Drop at the 16 limit | 2.8 studs | 1.3 to 2.2 |
| Drop at the top of a jump, at the 16 limit | 5.2 studs | 1.3 to 2.2 |
| Knocked loose at both limits | 5.3 studs | 2.0 to 3.4 |
| Knocked loose at the top of a jump, at both limits | 8.2 studs | 2.0 to 3.4 |

- **The six-stud target is achievable on level ground, if measured correctly.** It means the distance from the release point to the **first landing** of an ordinary drop. Sliding is recorded separately, because a drop at the top of a jump could otherwise reach about 7 studs. Drops off ledges or slopes travel farther and are outside the target [Test].
- **The falling limit is reasonable.** A normal jump lands at about 53 studs/s, so 60 does not affect ordinary play. It is reached after falling about 9 studs. It applies only at release, never to a package that is already falling [Test].
- **Knocked-loose packages need their own spin limit.** Version 0.3 had none. A fast spin turns into sideways speed when the package touches the ground, and a cheater's device could report any spin. At 12 radians/s, the edge of a package about 3 studs wide moves at about 18 studs/s, close to the sideways limit.
- **Low bounce:** the package uses a low-bounce surface setting so that landings stay readable [Test].
- **Remaining gap [Limit]:** a cheater could hold the package up to 14 studs away or up in the air before letting go. That moves it a little farther than an honest drop, but cannot complete a delivery without the section 7 checks.

### 4.6 Knock-loose reports

Detailed collision data exists only on the device simulating the part and is not replicated [Doc 5]. The server cannot confirm how hard a carried package was hit, so **a report is a request to let go, never proof of a collision.**

| The server checks | The server cannot check |
|---|---|
| The sender is the current holder | That a hit happened |
| The package is CARRIED and the contract is ACTIVE | How hard it was |
| Cooldown and rate limits (section 9) | That an unreported hit was hidden |
| Roughly how near the bar or scenery was, for the log only | |

- **What a false report gains:** at most the small knocked-loose movement above, with a 0.5 s delay. It never awards anything and cannot change the contract, stars or coins directly.
- **What hiding a hit gains:** the cheater keeps their grip past the sweeping bar. We accept this in the prototype [Limit]. The 6-stud check still catches a package that is left behind.

### 4.7 Other server backstops

| Situation | Server response |
|---|---|
| Position or speed is not a valid number, or the package is outside the map | Take control and treat it as "leaves the map" (section 6). Invalid numbers slip through ordinary comparisons [Doc 12], so this check runs first |
| The engine removed the package for falling too far [Doc 9] | Recreate it and treat it as "leaves the map" |
| Player disconnects | End the contract first, then clear the holder, take control and reset the package to the depot |
| Two events at nearly the same time | The first one handled changes the state; the other is refused |

### 4.8 Character reset

A reset can be noticed several ways: the character dies, is removed, or is replaced by a new one. Roblox reports a death only while the character is in the world [Doc 26], so the server listens for all three. Handlers may run after the character is already gone [Doc 22], so the cleanup never relies on the character still existing.

**Every way of ending a hold uses the same cleanup**, including drops, knocks, resets and leaving:

1. **Check** that this player is still the holder. If not, stop; the work is already done.
2. **Invalidate** the old operation: raise the package version and clear the holder.
3. **Detach** the hold. A missing character or attachment is not an error.
4. **Mark the package FREE** (loose).
5. **Return ownership** to the server.
6. **Apply the release limits** from section 4.5. Distance is measured from the last known hold point if the character is gone.
7. **Restore collision** with the old character, if it still exists, once they are apart.

Steps 1 to 6 run without waiting. Step 1 makes the cleanup safe to repeat: the first event does the work and later ones do nothing. The hold's parts are stored with the package, not the character, so removing the character cannot delete the package.

A reset also raises the player recovery number, which cancels any recovery in progress for the old character. The player then respawns as described in section 6.4.

| Reset happens during | Result |
|---|---|
| **Pickup** | A pickup runs without waiting, so the reset is handled fully before or after it. Before: refused, because the player is not alive. After: treated as attaching |
| **Attaching** | Ordinary drop from where the package is, or a correction if it is over 14 studs away |
| **Carrying** | Ordinary drop |
| **Recovery, after entering water while carrying** | The package is already detached, and its recovery finishes normally and counts once. The player's own move is cancelled and replaced by the respawn |
| **The 2 s wait for a loose package** | The package's recovery continues; it does not depend on the character |

The reset itself adds no recovery. If the dropped package then falls in the water, that counts separately, as the approved spec says.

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
| **Pickup** | Validate, record the holder and raise the package version; turn off collision with the carrier; unanchor; give the carrier ownership; **then attach the hold** |
| **Carrying** | Run the section 4.4 checks about 10 times a second |
| **Release** | Follow the cleanup in section 4.8: raise the version and clear the holder; **detach the hold**; mark FREE; take ownership; apply the section 4.5 limits; restore collision once apart |
| **Recovery** | Record RECOVERING and raise the version; detach if held; take ownership; stop all motion; anchor; wait if required; **check the contract ID and version again**; move; mark FREE (parked) |
| **Delivery** | Record DELIVERED and raise the version; detach if held; anchor |

Within each step, everything happens without waiting, except the marked wait in Recovery and restoring collision after a release.

- **How sure we are:** the documentation supports the reason for this rule, but does not say what happens to the character's ownership at the moment of detaching. The test must confirm the character stays under its player's control [Test].
- **Set ownership after every unanchor.** An anchored part that stands alone returns to automatic ownership when unanchored [Doc 1].
- **Late updates:** Roblox does not document what happens to physics updates already on their way when ownership changes. The server repeats its release limits once, on the next check [Test].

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
| Outer limit while carried | 14 studs | Just above the farthest valid pickup when standing still. May need more room for lag (section 4.4) |
| Release speeds | Section 4.5 | Keeps drops from becoming throws |
| Knocked-loose spin | About 12 radians/s | Keeps the edge speed near the sideways limit |
| Player recovery | 3 s to request, 5 s to confirm | Limits the longest possible hold to about 8 s |

**Server Authority stays off** for the prototype. Using the Input Action System and instance streaming now keeps that switch open.

## 6. Checkpoints and recovery

### 6.1 Checkpoints

**A checkpoint activates when the server confirms that:**
1. The contract is ACTIVE and this checkpoint is not already activated.
2. The player holds that contract's active package, and it has finished attaching (section 4.4).
3. The player is inside the checkpoint's area, according to the server.

There is no check on earlier checkpoints. The server then tells the player's device to show the flag, message and chime.

**Recovery point:** the activated checkpoint with the highest position number, or the depot if none is active. The number only ranks recovery points; it never limits activation.

### 6.2 What triggers a recovery

**Water** is defined by marked water areas, checked by the server several times a second. The device can show the splash at once, but the server decides the recovery. The water is an ordinary see-through surface, not Terrain water. Roblox characters swim only in Terrain water [Doc 15], so there is no swimming to turn off.

| Trigger | Server action | Recoveries |
|---|---|---|
| Carrier enters water | Detach the package and move it to the recovery point; recover the player (section 6.3) | +1 |
| Player enters water without the package | Recover the player only | 0 |
| Loose package enters water or leaves the map | Mark it RECOVERING at once so it cannot be picked up, show it sinking, wait 2 s, then move it to the recovery point | +1 |
| Return Package pressed | Allowed only if the contract is ACTIVE and the package has been FREE for 10 s. Moves the package only | +1 |
| Character reset | Ordinary drop (section 4.8); the player respawns at the recovery point (section 6.4) | 0 |
| Player leaves | End the contract and reset the package to the depot | None |

**Counting once:** RecoveryService asks PackageService to change the package to RECOVERING, and adds 1 only if that change is accepted. A package already RECOVERING refuses further triggers, so one accident never counts twice.

**The package never waits for the player's device.** The server moves it, and it arrives FREE, parked and beside the player's return spot, even if the player's screen is still loading. After the 2 s wait, the server confirms the contract ID and package version before moving anything.

### 6.3 Recovering a player safely

The player keeps their current character. Reloading it would also clear their interface and tools [Doc 14], and would be slower.

| Step | What the server does | Limit |
|---|---|---|
| **1. Protect** | If the player is already being recovered, ignore the new trigger, unless it is Deliver again, which replaces the current recovery. Raise the player recovery number, release any package, and anchor the character's root part. Water checks and pickups are off for this player | Immediate |
| **2. Request** | Ask Roblox to load the area around the recovery point, always with a time limit | 3 s |
| **3. Check again** | Same player, same living character and same recovery number. If not, stop: a newer recovery or a new character has taken over. Then read the player's **current** recovery point, in case the contract changed | None |
| **4. Move** | Stop all movement and place the still-anchored character on the return spot, using `PivotTo()` [Doc 21] | Immediate |
| **5. Wait for the device** | Ask the player's device whether the ground there has loaded. Continue when it says yes and is not paused, or when time runs out | 5 s |
| **6. Check and release** | Repeat step 3, then make the server's own safety check below. If it passes, unanchor, clear any speed and give the character back to its player | Immediate |
| **7. Watch** | Turn water checks and pickups back on once the server sees the player near the return spot for two checks in a row. If the player is instead clearly below it, about 3 studs or more [Test], start again from step 1 without counting a recovery | 1 s |

**No one is left frozen.** Only a newer recovery, a new character or the player leaving can stop a recovery early. A contract change alone never does. It only changes where the player is sent, because stopping there would leave the character anchored.

**Who decides.** The server alone decides when a recovery is complete. The device's answer can only shorten the wait in step 5. It is **never proof that the spot is safe**, and it has no effect on the package, the recovery count or the contract.

**The server's safety check (step 6).** This is the same whether or not the device answered. Using its own copy of the world, the server confirms that:
- the character is at the player's current return spot;
- there is solid ground directly below it; and
- the spot is not in water.

Return spots are fixed, on flat ground and at least 10 studs from any hazard, so this should always pass. If it fails, the server places the character again once. If it fails again, the server logs an error and loads a new character at the recovery point (section 6.4).

**What each answer from the device leads to**

| Device's answer | Result |
|---|---|
| **Ground has loaded, not paused** | The wait ends early, then step 6 runs |
| **No answer within 5 s** | The wait ends, then step 6 runs. A short "Loading" message stays on screen until the device has loaded the ground |
| **Says "loaded" when it is not** | The wait ends early. Only that player is affected: Roblox may pause them, or they fall and step 7 recovers them again |
| **Never answers on purpose** | The player gains nothing and waits the full 5 s |
| **Late answer from an earlier recovery** | Ignored. The question carries the recovery number and the answer must repeat it. The number is only a label for matching replies, not a secret or proof |
| **Answer outside step 5** | Ignored |

**How Roblox's pause helps.** With the PauseOutsideLoadedArea setting, Roblox pauses a character when any part of it is outside the area its device has loaded [Doc 23]. This matters **after** release: a player whose ground is missing should freeze in place instead of falling [Test]. GameplayPaused, the value that reports this, is set by the device and copied to the server [Doc 14]. The server therefore treats it as a hint, like the device's answer.

**Known limit [Limit].** The server can guarantee that the return spot is safe in its own copy of the world. It cannot know for certain what a device has loaded. A player on a very slow device could still be released early and fall. Roblox's pause and step 7 handle that. A fall after step 7 is covered by the normal rules: water starts another recovery, and falling off the map causes a respawn. Neither counts as a recovery, because the package is already parked.

**Why the time limits stay**
- The loading request gives **no result and no guarantee**, and Roblox abandons it when the device is low on memory [Doc 14]. Finishing step 2 is therefore never treated as "loaded".
- Moving first and asking second helps, because Roblox loads the area nearest the character with the highest priority [Doc 18].
- The server also uses its own timer, so nothing waits forever. The longest hold is about 8 s. We found nothing in the documentation that makes 5 s unsuitable. We expect about a second on most devices, because the whole island is well inside Roblox's default 1,024-stud loading distance [View, Test].
- An anchored character cannot fall or be pushed, and belongs to the server [Doc 1]. Anchoring the root part holds the whole body [Doc 2].

We do not send the player to a different place, because the approved spec says they return to the last checkpoint. If tests show players still falling, the next option is to make only the small return pads always present (section 12).

**Cost to the player:** the timer keeps running, as approved. A slow device could therefore lose up to 8 s and miss the time star. Log how long recoveries take, and review this with playtest data [Limit].

**The Deliver again button** uses the same steps to return the player to the depot. It never counts as a recovery.

**Late position updates:** Roblox does not document what happens to a player's updates already in transit when their character is anchored and moved. Step 7 also covers this [Test].

### 6.4 First spawn and respawning

Roblox's respawn setting accepts only a **SpawnLocation** object, not a position [Doc 14].

**Four SpawnLocations** are used: one at the depot and one at each checkpoint's approved return spot. This does not change the world layout. Each is in the world, anchored, enabled and neutral, so any player can use it [Doc 14, Doc 20]. The switch-team-on-touch option stays off. The default 10 s force field [Doc 20] is set to 0, because nothing here needs it.

**The problem with the first spawn.** By default, Roblox loads a character as soon as a player joins. If the respawn setting is still empty at that moment, Roblox picks a random eligible SpawnLocation [Doc 20], which could be a checkpoint. We found no documented promise that a script can set it first.

| Option | Assessment |
|---|---|
| **A. Turn off automatic loading, set the depot, then load the character** | **Chosen.** The order is certain, because no character exists until the server asks for one. Roblox documents this setup, with examples [Doc 14] |
| **B. Keep automatic loading and set the depot when the player joins** | Less to manage, but depends on unconfirmed timing |
| **C. Keep automatic loading and move the character if it appears in the wrong place** | The player may see the wrong place first. Roblox also announces a new character **before** moving it to its spawn [Doc 14], so an early move could be undone |
| **D. Enable the checkpoint SpawnLocations only once they are reached** | The setting is shared by everyone on the server, so one player's checkpoint could affect another's spawn |

**The cost of option A:** with automatic loading off, Roblox no longer respawns anyone, so the server must do it after every death [Doc 14]. One small routine in RecoveryService handles both cases. It uses Roblox's own SpawnLocations and loading call, not a custom spawning system.

**The loading routine**

| Step | First spawn | After a death or reset |
|---|---|---|
| **1. Start** | The player joins, or is already present when the server script starts | The section 4.8 cleanup runs first |
| **2. One at a time** | If a load is already waiting or running for this player, stop | Same |
| **3. Prepare** | None | Wait 5 s, the same as Roblox's default delay [Doc 26]. During this time, request loading around the recovery point with a 3 s limit |
| **4. Set the spawn** | Set the respawn setting to the **depot** | Set it to the player's **current recovery point** |
| **5. Load** | If the player is still in the game, load the character | Same |
| **6. Confirm** | Once the server sees the living character near the correct spot, turn on pickups and water checks | Same |

- **Step 2 matters:** loading a new character removes the old one, which could otherwise look like another reset and start a second load.
- **Choosing the point in step 4, just before loading,** means a run that ends during the 5 s wait cannot send the player to an old checkpoint.
- **RecoveryService also updates the setting** when a checkpoint raises the recovery point and when a run starts or ends. Touching a SpawnLocation does nothing by itself.
- **Wrong place:** if the character is not near the correct spot within 3 s, the server moves it using section 6.3, without counting a recovery. This should not happen, and is logged.
- **Failed load:** if there is no living character 10 s after loading was requested, log it and try once more. Without automatic loading, a player could otherwise be left without a character [Test].
- **Interface:** the game's on-screen interface is not copied to a player until their first character loads [Doc 27]. The first load therefore starts as soon as the player joins.

## 7. Completing a delivery

The server checks the package's position about 10 times a second while the contract is ACTIVE.

1. The package is CARRIED or FREE and has the active contract's ID.
2. Its center is inside that contract's delivery zone for 0.5 s without a break. A 14-stud correction or a recovery restarts this time.
3. A FREE package must be loose and under server control. A CARRIED package must have finished attaching and be within 6 studs of its hold point at every check.
4. Its position is a valid number and inside the map. This is checked before anything else.
5. The contract is still ACTIVE.
6. The contract is marked COMPLETED **before** any reward is given.
7. RewardService works out stars from official time and recovery count, then adds session coins.

Checkpoints and the route taken are not inputs to this process. Touch events may trigger effects but never completion. No message from a player can start, speed up or confirm a delivery.

Steps 5 to 7 run together with nothing that waits in between. However many times the checks pass, one contract completes once, is calculated once and pays once. This works because prototype coins exist only in the server's memory. Saving rewards in Phase 3 will involve waiting, and will need its own protection against duplicates.

## 8. Obstacles

| Obstacle | Approach | Fallback |
|---|---|---|
| **Gap** | Fixed scenery with a ramp | None needed |
| **Moving platform** | Physics-driven along a fixed track and kept under server ownership, so every player sees the same platform. A loose package on it is also server-owned. This extends Roblox's advice to give loose parts on a vehicle the same owner as the vehicle [Doc 1, View] | Slower movement or longer stops. If riding still jitters, research moving it on each device from a shared clock |
| **Sweeping bar** | Physics-driven swing at a constant, readable speed. The carrier's device detects hits on a carried package and asks the server to release it (section 4.6) | Slower swing or lighter push |

**Different owners on the platform and bar:** the player and a carried package are simulated on the player's device, while the platform and bar are simulated by the server. The device therefore sees them slightly late. Riders may jitter or slip, and the measured strength of a bar hit may be wrong or zero. We found no official guidance on this, and only weak forum evidence from differently built platforms. Both need early tests with lag, including with a second player watching (section 13.3) [Test].

Obstacle ownership is set explicitly to the server, because automatic ownership can pass a nearby moving part to a player [Doc 1].

Moving obstacles run on a repeating cycle and use tags, so new copies need no new code.

## 9. Messages between player and server

| Direction | Message | Server's response |
|---|---|---|
| To server | Request pickup, naming the package | Checks section 4.3 |
| To server | Request drop | Sender must be the holder |
| To server | Report knocked loose | Sender must be the holder; ends the hold only and is never treated as proof (section 4.6) |
| To server | Request Return Package, naming the package | Checks section 6.2 |
| To server | Answer: recovery area has loaded | Must match the current recovery. Can only shorten that player's own wait; never proof (section 6.3) |
| To server | Request new run | Current contract must be COMPLETED |
| To player | Contract, package or checkpoint changed | Not applicable |
| To player | Recovery started, delivery result, request refused | Not applicable |
| To player | Question: has the recovery area loaded? | Not applicable |

Players never send positions, times, stars, coins or "I delivered it". The package named in a request must match the server's record of the sender's current contract. Package versions, recovery numbers and other internal values are never accepted from players as proof of anything. The recovery number is sent once, only so that a late answer can be recognized and ignored (section 6.3).

**Messages to players may arrive before the object they mention,** or the object may never load [Doc 19]. Devices must handle a missing object, and messages include any position needed for markers.

**Rate limits:** each player can send a burst of about 10 requests, refilling at about 5 per second (provisional). Extra requests are ignored. Roblox's own limit is about 500 per second and delays the excess instead of dropping it [Doc 11], so it is not a substitute for ours.

## 10. Configuration

| Config | Contains |
|---|---|
| **Packages** | Size, weight, carry speed, hold method and force, knock-loose limits, release speed and spin limits |
| **Contracts** | Package type, start, delivery zone, checkpoints with position numbers, star thresholds, coins |
| **Tuning** | Pickup range, delays, check rates, lag allowance, attach time, outer limit, rate limits, recovery time limits, cheat-check limits |

All provisional values, including the 1:30 star, live here so playtest changes need no code edits.

## 11. Cheat protection

- **Enforced from the start:** holder, range, attach and distance limits, package ID, contract state, zone, cooldowns, release speed and spin, valid positions, server control of loose packages and one reward per contract.
- **Logged only in the prototype:** impossible movement, such as a jump of more than 60 studs between checks that the game did not cause. Recoveries and respawns are excluded. Sideways movement is averaged over time, since Roblox warns that simple checks can flag players with unstable connections [Doc 10]. A flagged run is marked in the log so we can see how often this happens before enforcing anything.
- **Also logged:** a delivery faster than a straight line from the depot to the door would allow at 24 studs per second, or about 8 seconds. No shortcut can beat a straight line, so this does not flag shortcuts. Roblox suggests fastest-time checks as a signal, not proof [Doc 16].
- **Never used as evidence:** skipped checkpoints, the route taken or a merely fast time.

**Known limit [Limit]:** Roblox cannot verify physics on parts a player's device controls [Doc 1]. The server alone decides completion, but for a carried package it relies on positions that come from the carrier's device. A cheater could move themselves and a carried package to the door and pass the zone check. They could also use their character to shove a loose package. Server checks on delivery limit what can be claimed, but **do not make client-controlled physics cheat-proof**. Package ownership cannot fix this, because the character itself is client-controlled. This is acceptable while coins are temporary, but must be resolved before rewards are saved in Phase 3.

## 12. Input, interface and streaming

- The Input Action System provides touch, keyboard and controller bindings for each action, and reports which device is in use so prompts match.
- One pick up / drop button changes with the package state. It sends the specific request shown, not a toggle. Return Package appears only when allowed.
- Buttons show a pressed state at once while waiting for the server.

**Streaming stays on.** Roblox sends parts of the world to each device as needed. The streaming mode is a setting on **Models**, not on single parts [Doc 18], so anything needing a specific mode must be a Model.

| Object | Built as | Streaming mode | Why |
|---|---|---|---|
| **Package** | A Model with one simple solid main part; any decoration is welded on and weightless | Persistent (always present) | One small object that the marker, carrying and recovery all depend on. The only use of this mode |
| **Lighthouse** | One or more static Models, separate from the delivery zone | Normal | It is scenery, and the island fits well inside the default 1,024-stud loading distance. The goal marker uses a position sent by the server, so it works even if the lighthouse is not loaded |
| **Moving platform and sweeping bar** | One Model each | Atomic (arrives complete) | A device never sees half an obstacle |
| **Checkpoint gates** | One Model each | Atomic | The flag, light and arch appear together |
| **Recovery points and SpawnLocations** | Parts of the ground | Normal | Respawning is handled by the server. Section 6.3 handles loading |
| **Everything else** | Small Models | Normal | Roblox advises against large containers [Doc 19] |

- **Package:** Persistent models are meant for a small number of parts that must always be present [Doc 18], which fits one package. The documentation does not say how quickly a persistent model created during play reaches a device [Test].
- **Lighthouse:** version 0.3 kept it always loaded. That is not needed at first. If it disappears on low-memory phones, try Roblox's lightweight distant models (SLIM), which need the place saved to Roblox and Team Create turned on [Doc 24]. If that fails, keep one simple lighthouse shape always present [Test].
- **Always present does not mean always simulated.** A device simulates physics only in loaded areas, even for persistent models [Doc 18]. This is one more reason section 6.3 waits for the ground to load.

**Starting world settings**, all recommended by Roblox [Doc 18, Doc 19, Doc 22]:

| Setting | Value |
|---|---|
| Minimum / target loading distance | 64 / 1,024 studs (the defaults) |
| When a player enters an unloaded area | PauseOutsideLoadedArea |
| Model streaming | Improved |
| Unloading | Opportunistic |
| Event handling | Deferred |

Predictive streaming can prepare respawn areas automatically, but Roblox skips it on devices short of resources [Doc 18]. It stays off at first and can be tried later.

**Checks that happen only on the server:** pickup range, carry distance, checkpoint areas, water, map limits, the delivery zone, recovery counting, the timer and rewards. The server always sees the whole world [Doc 19], so none of these depend on what a device has loaded.

## 13. Test checklist

No test has been run. Lag tests use Studio's Network Simulator, which adds delay and packet loss [Doc 25].

### 13.1 Core tests

| Area | Passes when |
|---|---|
| **Carry method** | The section 5.6 measures are met |
| **Pickup** | A pickup from the full 8 studs, facing away, is not dropped at once. Repeat while running away at 200 ms delay, and record the greatest distance |
| **First spawn** | Every new player first appears at the depot, never at a checkpoint. Repeat 50 joins, including the first player on a new server and with heavy delay |
| **Respawn** | Every death or reset leads to exactly one new character, at the current recovery point. A run that ends during the wait leads to the depot |
| **Attaching** | Placing the package in the delivery zone or a checkpoint during the first second does nothing except release it |
| **Distance limit** | A loose package can roll or be pushed more than 14 studs from everyone without being moved back, and can still be delivered |
| **Message flood** | Hundreds of requests per second change nothing and do not slow the game |
| **Ownership** | Studio's ownership display shows the carrier only while CARRIED and the server at all other times; the player's character never changes to server ownership on release, except during a recovery |
| **Faked physics** | Extreme speeds, spins, invalid positions and far-away releases never complete a delivery or lose the package |
| **Checkpoints** | Delivery succeeds with every combination of 0, 1, 2 or 3 activated; CP3 activates when CP1 and CP2 were skipped; going back never moves the recovery point back |
| **Shortcuts** | An unusual land route completes normally and is not flagged |
| **Water** | Every entry triggers the right recovery, counted once even at 200 ms delay; swimming across is impossible |
| **Third star** | Repeated drops and manual pickups count 0; Return Package counts 1 |
| **Delivery** | Carried and loose packages both work; a wrong package, zone or contract state never does |
| **Leaving** | Never loses the package or blocks the next run, including in the moment of pickup or recovery |

### 13.2 Timing, recovery and safety tests

| # | Test | Passes when |
|---|---|---|
| 1 | **Pickup and drop together.** Send both from one player in the same instant, in both orders, many times. Send competing pickups from two connections | Never two holders, two packages or a package stuck between states. Each request is fully accepted or fully refused |
| 2 | **Old work after a new run.** Start the 2 s package wait, a player recovery and an attach timer; then end the run and start another before each finishes | None changes the new contract, package, recovery count or character |
| 3 | **Recovery while loading.** Recover with loading distance at its 64-stud minimum, with heavy delay, and on a low-memory phone | The player never stays below the return spot. Protection always ends within about 8 s. The recovery counts once. Repeat with the device's answer missing, false, late and from an earlier recovery: only that player's wait changes |
| 4 | **Reset while attaching** | One ordinary drop, 0 recoveries, one respawn at the recovery point, and the package can be picked up again |
| 5 | **Reset during recovery.** Reset at each step of section 6.3 and during the 2 s package wait. Also complete the delivery and press Deliver again during a recovery | The player is never left frozen. After a reset: one respawn at the right place. The old recovery stops. The package recovery finishes and counts once |
| 6 | **Ordinary drops** while standing, running, jumping, turning and riding the platform | Never rises after release. First landing is within 6 studs of the release point on level ground. Slide distance is recorded. On the platform, distance is measured relative to it |
| 7 | **Knock-loose spin and impact.** Hit at several bar speeds, on flat ground, against walls and mid-jump | Spin and speed stay within limits after release. It looks like a knock, not a launch. Landing and slide distances are recorded |
| 8 | **Two players** | See section 13.3 |
| 9 | **Repeated delivery.** Hold the package in the zone, slide it in and out, send faked requests and press Deliver again repeatedly | One completed contract, one reward calculation, one reward payment and no duplicate payment |
| 10 | **Phone performance and recovery.** Several full runs with repeated recoveries on a real lower-powered phone | Holds 30 frames per second with no lasting stutter, memory does not keep climbing, and every recovery ends safely |

### 13.3 Two-player synchronization test

This is a technical test only. It does not decide how multiplayer deliveries work, which stays open until Phase 2.

| Role | What they do |
|---|---|
| **Player A** | Runs the only active test contract and does all pickups, drops and deliveries |
| **Player B** | Has no contract, package or rewards. Watches from their own device, and physically interacts with the carrier, package and obstacles |

| Check | Passes when |
|---|---|
| **What B sees** | Package position, holder and state match the server after each pickup, drop, knock, recovery and delivery. Any delay is recorded |
| **Obstacles** | A and B see the platform and bar in nearly the same place. Both can ride the platform together |
| **B bumps the carrier** | Neither player is flung, and A keeps control |
| **B pushes a loose package** | It stays under server control and moves the same way on both screens |
| **B requests a pickup** | Refused, because B has no contract. This is a test rule and sets no precedent |
| **B leaves or resets** | A's contract, package and recovery count do not change |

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
| 11 | Are the provisional values in section 5.7 suitable? In particular, does 14 studs allow a fair pickup while running away with lag? | Carry test and playtests |
| 12 | Should Return Package be hidden while the package is already parked at a recovery point? Pressing it there would cost a recovery for nothing. The approved spec does not cover this | Your decision; nothing has been changed |
| 13 | Does an anchored, moved and released character return cleanly to its player, with no late position updates? | Recovery test |
| 14 | Does Roblox's pause reliably stop a player falling through ground that has not loaded? If not, should the small return pads always be present? | Recovery test on a low-memory phone |
| 15 | How much time do slow devices lose during a recovery, and is that fair for the time star? | Playtest data |
| 16 | Does the lighthouse stay visible on low-memory phones without being always loaded? | Greybox on a phone |

## 15. Build order once planning is finished

1. Project setup and script syncing.
2. Carry test in a flat room, comparing the soft and rigid holds. Include a simple moving platform and swinging bar, since both affect the choice.
3. Package states and pickup rules.
4. Greybox route with water, recovery, respawning and streaming settings.
5. Contract, delivery checks and results.
6. Checkpoints, then obstacles one at a time.
7. Lag, phone, two-player synchronization and faked-request tests.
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
- **Doc 14:** [Player](https://create.roblox.com/docs/reference/engine/classes/Player), for loading requests, respawn location, pause state, character loading order and the documented examples of manual character loading
- **Doc 15:** [HumanoidStateType](https://create.roblox.com/docs/reference/engine/enums/HumanoidStateType), for swimming
- **Doc 16:** [Server-side detection](https://create.roblox.com/docs/scripting/security/server-side-detection)
- **Doc 17:** [AlignOrientation](https://create.roblox.com/docs/reference/engine/classes/AlignOrientation)
- **Doc 18:** [Instance streaming](https://create.roblox.com/docs/workspace/streaming)
- **Doc 19:** [Streaming techniques](https://create.roblox.com/docs/workspace/streaming/techniques)
- **Doc 20:** [SpawnLocation](https://create.roblox.com/docs/reference/engine/classes/SpawnLocation)
- **Doc 21:** [PVInstance](https://create.roblox.com/docs/reference/engine/classes/PVInstance), for `PivotTo()`, the method for moving characters and packages
- **Doc 22:** [Deferred engine events](https://create.roblox.com/docs/scripting/events/deferred)
- **Doc 23:** [StreamingIntegrityMode](https://create.roblox.com/docs/reference/engine/enums/StreamingIntegrityMode), for pausing in unloaded areas
- **Doc 24:** [SLIM](https://create.roblox.com/docs/workspace/streaming/slim), for lightweight distant models
- **Doc 25:** [Studio testing modes](https://create.roblox.com/docs/studio/testing-modes), including the Network Simulator and multi-client tests
- **Doc 26:** [Humanoid](https://create.roblox.com/docs/reference/engine/classes/Humanoid) and [Players](https://create.roblox.com/docs/reference/engine/classes/Players), for death events, jump height, respawn delay and automatic character loading
- **Doc 27:** [Players guide](https://create.roblox.com/docs/players), for when the interface is copied to a player
- [Input Action System](https://create.roblox.com/docs/input/input-action-system)

**Official announcements:** [Server Authority release](https://devforum.roblox.com/t/full-release-ship-fair-and-competitive-games-with-server-authority/4727993) and [Script Sync release](https://devforum.roblox.com/t/full-release-studio-script-sync/4688454). 

**Where Roblox's sources disagree or stay silent**
- The security page still calls Server Authority a beta; the July 2026 announcement says it is fully released. We treat it as available, but not needed for this prototype.
- The Player page says a loading request guarantees nothing. The techniques page says that if the request succeeds, the nearby area should be present, but the request returns no result to check. We follow the stricter page.
- The Player page lists the request's default time limit as 0, but describes leaving it out as effectively infinite. We always set one.
- The Server Authority page says Tools are not fully supported; the announcement says they are.
- Unanchoring a lone part returns it to automatic ownership, but unanchoring one part of a larger mechanism restores its earlier owner. We set ownership explicitly either way.
- We found nothing on a character's ownership at the moment of detaching, or on physics updates already in transit when ownership changes or a character is anchored.

No official guidance was found on characters riding physics-driven platforms, so that approach is an assumption to test.

## Change log

| Version | Date | Changes |
|---|---|---|
| 0.1 | 23 December 2026 | First draft |
| 0.2 | 23 December 2026 | Sections 4 and 5 rewritten after an ownership and carrying review. The server now owns the package whenever it is not carried, replacing lingering and automatic ownership. Added hold IDs, parked and loose physics, server backstops, a pickup grace period, a release speed limit and measurable carry tests. Related updates in sections 2, 6 to 11 and 13 to 16. Confirmed gameplay decisions unchanged |
| 0.3 | 23 December 2026 | Full review of version 0.2. **Fixed:** a gap that let a cheater deliver during the pickup grace period; release speeds that allowed a throw of about 12 studs; the 16-stud correction, now a 14-stud limit that returns the package to its last valid position. **Simplified:** players no longer send hold IDs; substates folded into four states; fewer always-loaded objects. **Clarified:** what the grace period suspends, ownership order, knock-loose limits, recovery counting, rate limits and rigid-hold targets. Affects sections 2 to 16. No approved gameplay decision changed |
| 0.4 | 23 December 2026 | Targeted revision after an independent review. **Corrected:** respawning uses SpawnLocation objects (6.4); player recovery protects the player and confirms loading before release (6.3); message ordering limits, with a package version replacing the hold number (4.2). **Clarified:** drop and knock-loose physics, with a new spin limit (4.5); where the 14-stud limit applies (4.4); character reset cleanup (4.8); streaming modes, with the lighthouse no longer always loaded (12); two-player test roles (13.3). **Added:** decision status table, ten timing and safety tests (13.2) and four open questions (14). Related edits in sections 1 to 3, 5 and 7 to 16. Existing numerical values and approved gameplay decisions are unchanged |
| 0.5 | 23 December 2026 | Final clarification of two points. **6.3:** the server alone completes a recovery, using its own safety check; the device's answer only shortens the wait; missing, false and late answers are defined; the role and limits of Roblox's pause are explained. **Fixed:** a contract change during a recovery could have left the player frozen. Time limits unchanged. **6.4:** automatic character loading is turned off, so the depot is always set before the first spawn, and one small server routine handles later respawns. Matching edits in sections 2, 9, 13 and 16. The rest of the architecture, existing values and approved gameplay decisions are unchanged |
