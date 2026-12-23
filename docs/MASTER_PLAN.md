# DELIVERY CHAOS — MASTER PLAN

**Project type:** Roblox multiplayer experience  
**Working title:** Delivery Chaos  
**Document status:** Living master plan / pre-production  
**Version:** 1.0  
**Last updated:** 23 December 2026  

> **Current direction:** A third-person 3D multiplayer delivery adventure built around physics chaos, obstacle challenges, cooperative play, and a shared archipelago hub. Players accept deliveries, transport unusual packages across dangerous routes, earn rewards, customize their courier identity, and unlock new islands.

---

## 1. Executive Summary

Delivery Chaos is a Roblox game about making deliveries when the journey is anything but normal. Players work for a courier company operating across a chain of distinct islands. They meet at a central headquarters, choose delivery contracts, carry or transport packages through obstacle-filled routes, and return with rewards.

The game's identity is **funny, readable, physical chaos**. Deliveries should create memorable situations: a package bouncing away, two players struggling to move an oversized crate, a courier getting knocked off a moving platform, or a team narrowly completing a difficult route.

The game should be accessible to a broad Roblox audience. Players should be able to enjoy it solo, but cooperating with friends should create additional fun rather than being mandatory for basic progression.

The development strategy is to build a small but genuinely enjoyable vertical slice first. Additional islands, package types, vehicles, events, and progression systems should be added only after the core delivery loop has been tested with real players.

### 1.1 Product snapshot

| Area | Current decision |
|---|---|
| Platform | Roblox |
| Perspective | Third-person 3D |
| Main gameplay identity | Physics-based delivery chaos |
| Challenge structure | Obstacle routes, hazards, timed and optional bonus objectives |
| Multiplayer | Solo-friendly, with cooperative play encouraged |
| World structure | Shared main hub connected to multiple themed islands |
| Audience | Broad / family-friendly Roblox audience; accessible to casual and challenge-seeking players |
| Session format | Short delivery missions, with a persistent shared hub |
| Long-term progression | Currency, courier reputation/levels, cosmetics, vehicles, and island access |
| Monetization direction | Fair cosmetic-focused purchases and optional supporter features |

### 1.2 Design principle

**The delivery itself must be fun before rewards, unlocks, or purchases are added.** Progression should extend a fun game, not disguise a repetitive or frustrating one.

---

## 2. Vision, Audience, and Design Pillars

### 2.1 Vision

Create a lively multiplayer world where every delivery can become a funny, challenging, or memorable experience. Players should quickly understand what to do, enjoy the physical interactions, and have reasons to return with friends or continue improving their courier career.

### 2.2 Intended audience

The goal is broad accessibility, not a vague attempt to make every mechanic appeal to every person. The game should support several overlapping player types:

- **Casual players:** want short, easy-to-understand missions and funny moments.
- **Friend groups:** want cooperative tasks, shared failures, and memorable situations.
- **Challenge seekers:** want harder routes, optional objectives, medals, and leaderboards.
- **Collectors/customizers:** want vehicles, outfits, backpacks, emotes, and personal spaces to unlock or customize.
- **Solo players:** want to make progress without needing a party or waiting for other players.

The controls, interface, mission rules, and difficulty curve should be approachable for younger players while leaving room for mastery.

### 2.3 Design pillars

1. **Fun immediately.** A new player should move, pick up a package, and experience the main mechanic quickly.
2. **Readable chaos.** Physics interactions can be unpredictable, but the objective, hazards, and consequences should remain understandable.
3. **Cooperation creates stories.** Teamwork should make certain deliveries easier or more entertaining without making solo progression impossible.
4. **A world worth visiting.** The main headquarters should be a social place, not merely a menu with a 3D background.
5. **Short missions, long-term goals.** A player can enjoy one quick delivery and still have larger goals such as new islands, cosmetics, and mastery challenges.
6. **Fair progression and monetization.** Purchases should personalize the experience, not sell victory or remove deliberately created frustration.
7. **Mobile-first performance.** Controls, camera, physics, UI, and environment complexity must work on lower-powered devices as well as PC and other supported Roblox platforms.

---

## 3. Research and Lessons from Roblox

This section records design patterns to learn from. It does **not** mean copying another game's assets, branding, maps, characters, or proprietary systems.

### 3.1 Patterns from popular Roblox experiences

Roblox's 2026 Replay identified Brookhaven RP as the year's top experience by total hours, with Steal An Egg, 99 Nights in the Forest, Blox Fruits, and Adopt Me! rounding out the top five. The experiences span roleplay, simulation/collection, survival, action, and RPG play. This is evidence that Roblox's audience engages with different kinds of experiences; it is not proof that any one formula guarantees success. [1]

Patterns worth studying:

| Reference experience | Broad pattern to learn | How Delivery Chaos can apply it |
|---|---|---|
| Brookhaven RP | Social freedom and a place to spend time | Make the headquarters enjoyable to explore, socialize in, and customize. |
| Steal An Egg | A simple repeatable loop and visible collection/progression | Keep the delivery objective obvious and make earned progress visible. |
| 99 Nights in the Forest | Cooperative challenges and unpredictable situations | Add team contracts and route events that create shared stories. |
| Blox Fruits | Island-based progression and destination discovery | Give islands distinct identities, mechanics, and unlock goals. |
| Adopt Me! | Personalization, collection, and ongoing content | Offer courier outfits, vehicle styles, backpacks, emotes, and hub decorations. |

These are design references only. Delivery Chaos must have its own identity, mechanics, art direction, and content.

### 3.2 Roblox Creator Hub guidance

Roblox's Creator Hub recommends getting new players to the fun quickly, avoiding long tutorials, making social play accessible, and providing clear short-, medium-, and long-term goals. Its engagement guidance specifically recommends showing the game's distinctive fun within the first five minutes. [2][3]

Roblox's analytics guidance recommends prioritizing retention and engagement before spending heavily on user acquisition, then reviewing the effects of updates. It identifies D1 retention, average session time, D7/D30 retention, and monetization measures as useful indicators. [4][5]

**Implications for Delivery Chaos:**

- The first package should be visible and easy to reach.
- The first delivery should demonstrate the game's main physics mechanic.
- The tutorial should be taught through play, not a long block of text.
- Players should be able to join friends and understand the shared objective.
- We should measure where new players stop progressing instead of guessing why they leave.
- We should not spend heavily on promotion until the core loop and first-session experience are working.

### 3.3 Reddit developer/community observations

Recent Reddit discussions from Roblox developers repeatedly raise similar practical issues: unclear first actions, slow onboarding, delayed first rewards, weak core loops, and the need to test with fresh accounts and track drop-off through the opening minutes. Some developers share their own retention numbers and changes, but these are individual experiences, not verified platform-wide benchmarks. [6][7][8]

**Design implications:**

- Make the first action visually obvious.
- Let players earn their first delivery reward early.
- Test the opening using a new account, not only the developer's account.
- Track each step of onboarding: join, move, pick up, start delivery, complete delivery, receive reward, start another delivery.
- Treat community anecdotes as hypotheses to test, not universal rules.

---

## 4. Core Game Concept

### 4.1 Player fantasy

The player is a courier working for a delivery company that serves a chain of unusual islands. The company accepts ordinary and unusual delivery requests, but the routes are full of obstacles, hazards, and environmental surprises.

The humor should come mainly from the gameplay and physics: packages are awkward, routes are inconvenient, teamwork can be messy, and mistakes can create funny moments.

### 4.2 Core delivery loop

1. Spawn at the main Courier Headquarters.
2. Check the delivery board and choose an available contract.
3. Travel to the contract's island or regional delivery station.
4. Collect the assigned package.
5. Navigate the route, using movement, jumping, carrying, dropping, and later vehicle mechanics as appropriate.
6. Avoid hazards and complete optional objectives where possible.
7. Deliver the package and receive currency, reputation/XP, and a performance grade.
8. Return to the hub, customize or upgrade through earned progression, and choose another delivery.

### 4.3 Three connected gameplay loops

**Moment-to-moment loop:** Move, pick up, carry, maneuver, drop or throw when allowed, avoid hazards, cooperate, and deliver.

**Session loop:** Choose a contract, complete a short route, earn a result, and decide whether to try another contract or a harder challenge.

**Long-term loop:** Earn currency and reputation, collect cosmetics and vehicles, master routes, unlock islands, and participate in rotating events.

### 4.4 Mission length

Initial target: approximately **3–5 minutes per standard delivery**, subject to playtesting. Some later routes may be shorter, longer, or multi-stage. The aim is to make one mission satisfying without requiring a long session.

---

## 5. World Structure: The Archipelago

### 5.1 Main Hub — Courier Headquarters

The main hub is the shared social and operational center. It should feel like a place players want to visit, not just a lobby they immediately leave.

Proposed facilities:

- **Courier HQ:** central spawn and company identity.
- **Delivery Board:** browse and accept contracts.
- **Island Travel Terminal:** access unlocked regions.
- **Vehicle Garage:** view, equip, and customize vehicles when introduced.
- **Customization Shop:** outfits, backpacks, emotes, effects, and cosmetics.
- **Leaderboards:** showcase delivery records and achievements without making new players feel excluded.
- **Social Plaza:** meet other couriers, form parties, and show off cosmetics.
- **Event Area:** display seasonal or limited-time activities.
- **Training Corner:** optional practice area for package handling and movement.

### 5.2 Regional island hubs

Each major island may have a smaller local delivery station or outpost. These regional hubs can provide mission boards, local scenery, route entrances, and a sense of place.

The main hub remains the central meeting point. Regional hubs reduce the feeling that every mission begins and ends in the same location.

### 5.3 Proposed island progression

| Island | Theme | Gameplay identity | Possible hazards | Status |
|---|---|---|---|---|
| Island 1 — Starter Island | Bright coastal town | Teaches basic movement, package handling, and delivery | Gaps, simple moving objects, gentle slopes | MVP |
| Island 2 — Industrial Island | Factory and harbor | Heavy cargo and machinery routes | Conveyor belts, moving machinery, timed doors | Future |
| Island 3 — Frost Island | Snowy village and mountain routes | Slippery surfaces and reduced traction | Ice, snowstorms, sliding cargo | Future |
| Island 4 — Sky Island | Floating platforms and elevated routes | Precision movement and wind-based hazards | Wind gusts, moving platforms, narrow paths | Future |

The islands must not be only bigger maps with higher difficulty. Each new island should introduce a recognizable gameplay variation while reusing the same underlying delivery framework.

### 5.4 Initial world implementation

For the first prototype, keep the main hub and the first island within **one Roblox place** unless technical testing shows a strong reason to separate them. This reduces early networking, teleportation, and content-management complexity.

A multi-place experience can be considered later if the world becomes large enough to justify it. Do not build a multi-place architecture before the first delivery loop is validated.

---

## 6. Signature Gameplay Mechanics

### 6.1 Package handling

Packages are the central interactive objects. Their physical properties should change how players approach a route.

Proposed package types:

| Package type | Gameplay behavior | Priority |
|---|---|---|
| Standard | Basic pickup and delivery behavior | MVP |
| Fragile | Can be damaged by hard impacts or rough handling | MVP candidate |
| Heavy | Slower or more difficult to carry; cooperative handling may help | MVP candidate |
| Oversized | Awkward to move through narrow passages | Later |
| Bouncy | Reacts strongly to impacts and may bounce away | Later |
| Slippery | Harder to keep hold of during movement | Later |
| Mystery | Has a special or changing behavior | Later / event content |

The MVP should begin with a small number of package behaviors. Three well-tested types are better than seven unfinished ones.

### 6.2 Physics chaos

Physics should create surprising moments, but it must not make the game feel random or unfair.

Potential interactions:

- Pick up and carry packages.
- Drop packages and recover them.
- Throw packages only in clearly defined situations or game modes.
- Carry awkward or heavy packages with another player.
- Use ramps, moving platforms, fans, and environmental forces.
- Recover after mistakes instead of losing an entire run immediately.

**Important technical consideration:** Roblox physics can become difficult to control across clients and devices. The team must test network ownership, replication, collision behavior, and mobile performance early. Critical outcomes such as mission completion, package condition, currency, and rewards must be validated by the server rather than trusted solely to client input.

### 6.3 Obstacle challenges

Potential obstacle families:

- Moving platforms and timed gates.
- Narrow passages and ramps.
- Conveyor belts and rotating machinery.
- Slippery surfaces and slopes.
- Wind gusts and fans.
- Traffic or moving environmental objects.
- Breakable or collapsing route elements.

The MVP should use no more than three distinct obstacle types. Each obstacle must be readable before it becomes dangerous, especially on mobile screens.

### 6.4 Delivery disasters and random events

Later missions can include limited, understandable route events such as:

- Sudden rain that changes traction.
- Temporary road closures.
- A moving platform changing direction.
- A delivery rush with a shorter timer.
- A special package condition.

Random events should add variety without making success depend entirely on luck. Players should be able to understand what happened and how to respond.

### 6.5 Team deliveries

Some contracts can reward cooperation:

- Two-player heavy cargo.
- Separate switches that must be activated together.
- A player opening a route while another carries the package.
- Multiple packages delivered within one contract.
- Shared bonus objectives.

Solo players must still be able to access the main progression path. Where a mission is designed for multiple players, make that requirement clear before accepting it.

### 6.6 Delivery rating

A delivery result can consider:

- Completion.
- Completion time.
- Package condition, where relevant.
- Optional route objectives.
- Teamwork bonus, where relevant.

Avoid making speed the only measure of success. Different playstyles should have opportunities to earn good results.

---

## 7. Game Modes and Activities

### 7.1 MVP modes

1. **Standard Delivery:** a basic contract from pickup to destination.
2. **Timed Delivery:** complete the same kind of route within a target time.
3. **Co-op Delivery:** optional team-oriented contracts, including heavy or awkward packages.

The initial version does not need a large mode selection. The focus is making a small number of missions satisfying and replayable.

### 7.2 Later modes

- **Route Challenge:** a fixed course with medals or leaderboard times.
- **Delivery Rush:** several deliveries within one time limit.
- **Endurance Route:** increasingly difficult obstacles until the player/team fails or finishes.
- **Special Event Contract:** temporary routes and themed packages.
- **Community Challenge:** shared milestone goals, if the player base supports them.

### 7.3 Failure philosophy

Failure should be funny and recoverable where possible. Dropping a package should usually create a new problem to solve, not instantly end the mission. Severe failure can reduce the grade or reward, but avoid punishing players so harshly that experimentation becomes unpleasant.

---

## 8. Progression and Rewards

### 8.1 Core progression tracks

- **Coins:** common currency earned from deliveries and challenges.
- **Courier XP / Reputation:** measures overall progress and unlocks contracts or regions.
- **Island access:** earned through clear progression milestones, not purely through payment.
- **Cosmetic collection:** outfits, backpacks, vehicle designs, emotes, and delivery effects.
- **Route mastery:** medals, personal bests, optional objectives, and records.

### 8.2 Rewards philosophy

- Give a clear reward after a completed delivery.
- Make early progression feel responsive.
- Show players what their next achievable goal is.
- Do not make the first island feel like a chore that must be endured before the real game starts.
- Keep core gameplay access available without purchases.
- Avoid excessive grind and compulsory daily chores.

### 8.3 Vehicles

Vehicles are a possible expansion, not a requirement for the first prototype. When introduced, they should add variety and personality to travel. Vehicle differences should be understandable and balanced. Paid vehicle cosmetics should not provide a competitive advantage.

---

## 9. Social Systems

Social play should be naturally supported, not forced.

Possible systems:

- Invite or party up with friends.
- Join a delivery contract as a group.
- Public matchmaking for co-op missions.
- Emotes and character interactions in the hub.
- Vehicle and outfit showcases.
- Leaderboards for route mastery.
- Private servers, subject to Roblox features and the team's preferences.

Do not isolate every player in a separate private instance by default. The main hub should make it easy to encounter other players and form groups, while allowing solo players to play comfortably.

---

## 10. Monetization Strategy

### 10.1 Guiding rule

**Players should be able to enjoy the complete core game without spending Robux.** Purchases should focus on expression, convenience that does not create unfair advantages, and optional support for the developers.

### 10.2 Potential products

| Product | Example | Timing |
|---|---|---|
| Cosmetic outfits | Courier uniforms, hats, themed costumes | After core loop is validated |
| Backpack cosmetics | Pizza box, oversized parcel bag, themed backpack | After core loop is validated |
| Vehicle cosmetics | Paint, decals, accessories, visual trails | After vehicles exist |
| Emote packs | Celebrations and funny reactions | Later |
| Hub/garage decorations | Personal display or garage themes | Later |
| Supporter pass | Cosmetic badge, nameplate, or non-competitive perks | Only if players value it |
| Seasonal reward track | Free and paid cosmetic paths | Only after sustainable update capacity exists |

### 10.3 Avoid

- Pay-to-win vehicles, movement, or equipment.
- Purchases that directly determine delivery success.
- Artificially slowing basic progression to sell a shortcut.
- Forced interruptions that harm the delivery experience.
- Paid random-item systems as an initial monetization strategy.

If any randomized paid item is considered in the future, Roblox's current rules and any applicable regional restrictions must be reviewed before implementation. The simplest early approach is to sell clearly described, non-random cosmetics.

### 10.4 Monetization timing

Do not prioritize shop development ahead of a fun prototype. Design the economy so future cosmetics can fit naturally, but focus initial development on gameplay, performance, and retention. Roblox's monetization guidance recommends thinking about purchase value and future monetization options early, while using analytics to understand conversion and revenue once the experience has players. [9]

---

## 11. First-Time Player Experience (FTUE)

The first session is a critical design priority. Roblox recommends getting players into the fun quickly, avoiding long tutorials, and making social play accessible. [2][3]

### 11.1 Proposed opening sequence

| Approx. time | Player experience | Design purpose |
|---|---|---|
| 0–20 seconds | Spawn at headquarters; see the delivery board and activity nearby | Establish the world and show an obvious first action |
| 20–60 seconds | Follow a clear marker to a visible package | Teach movement and interaction through play |
| 1–2 minutes | Carry the package through a simple obstacle | Demonstrate the game's main mechanic |
| 2–3 minutes | Complete the first delivery | Deliver the first success and reward quickly |
| 3–5 minutes | See the next contract, a cosmetic goal, or the next island preview | Present a reason to continue |

These are prototype targets, not guaranteed retention benchmarks. Test them with new players and adjust based on observed behavior.

### 11.2 Tutorial rules

- One instruction at a time.
- Prefer world markers and contextual prompts to long dialogue.
- Show controls appropriate to the player's device.
- Let players move and interact as early as possible.
- Make the first package and destination visually clear.
- Avoid explaining systems that the player does not need yet.

---

## 12. MVP — First Playable Version

The first release target is a **vertical slice**, not a full island-hopping live-service game.

### 12.1 MVP scope

| Feature | MVP target |
|---|---|
| World | One small headquarters and one starter island |
| Roblox architecture | One place initially |
| Players | Solo works; small co-op group is supported and tested |
| Contracts | A small set of standard delivery routes |
| Packages | Standard plus two additional behaviors (proposed: fragile and heavy) |
| Obstacles | Up to three readable obstacle types |
| Core actions | Move, interact, pick up, carry, drop/recover, deliver |
| Rewards | Coins and simple courier XP/reputation |
| UI | Delivery board, objective marker, package status, results screen |
| Saving | Basic persistent player progress, tested for reliability |
| Customization | A small set of earned cosmetic rewards, if time permits |
| Analytics | Track the opening funnel and mission completion |

### 12.2 Explicitly out of scope for MVP

- Multiple islands.
- A large open world.
- Complex vehicles and vehicle physics.
- A large number of package types.
- Large seasonal events.
- Deep trading or player-to-player economy.
- Complex crafting or equipment stats.
- Competitive PvP.
- Paid randomized item systems.
- A fully featured shop.

These features can be considered after the core loop works.

### 12.3 MVP test questions

1. Can a new player identify what to do without reading a long tutorial?
2. Is picking up and carrying a package satisfying?
3. Are the obstacles understandable and fair?
4. Is a delivery enjoyable when played solo?
5. Does co-op create extra fun rather than extra confusion?
6. Does the player want to attempt another delivery without being forced by a reward timer?
7. Does the experience run acceptably on mobile devices?

---

## 13. Technical Direction

This is a preliminary architecture direction. Implementation details should be confirmed during prototyping and checked against current Roblox documentation.

### 13.1 Development platform

- Roblox Studio.
- Luau scripting.
- Desktop development with frequent mobile-device testing.
- Modular systems designed to support additional islands and contract types.

### 13.2 Suggested system boundaries

- **Player system:** player state, controls, interaction prompts, and character setup.
- **Package system:** package definitions, handling state, condition, and behavior.
- **Contract system:** mission definitions, objectives, timers, and completion conditions.
- **Obstacle system:** reusable hazard and route components.
- **Reward system:** server-validated currency, XP, and delivery results.
- **Progression system:** reputation, unlocks, and island access.
- **Cosmetic system:** equipped appearance and owned cosmetic items.
- **Persistence system:** saving and loading player progress.
- **Analytics system:** onboarding and mission funnel events.

### 13.3 Data-driven content

Where practical, define packages, contracts, obstacles, islands, and rewards through configuration data rather than duplicating code for every new item. This should make future content additions more manageable.

### 13.4 Server validation and exploit resistance

The server should validate important gameplay outcomes, including:

- Contract acceptance and completion.
- Delivery destination and package state.
- Currency and XP rewards.
- Unlocks and purchases.
- Saved player progression.

The client can handle input and visual feedback, but should not be trusted as the sole authority for rewards or progression.

### 13.5 Physics and networking

Physics is central to the concept and must be prototyped early. Test:

- Package ownership and replication.
- Carrying and dropping behavior under network latency.
- Collision stability and recovery from stuck objects.
- Player-to-player interactions.
- Server and client performance with several active packages.
- Mobile touch controls and camera behavior.

Keep the number of active physics objects controlled. Do not allow a crowded hub to create unnecessary physics load.

### 13.6 Persistence

Save only the data the game needs, such as currency, XP/reputation, unlocks, and owned/equipped cosmetics. Implement safe update patterns, error handling, and protection against duplicate or lost rewards. Test leaving during a delivery, reconnecting, and simultaneous sessions before public launch.

### 13.7 Performance and accessibility

- Design and test for mobile first.
- Use clear, large interaction targets.
- Keep the camera and UI readable during movement.
- Limit unnecessary high-detail assets and active physics objects.
- Test on lower-powered devices and unstable connections.
- Keep mission objectives understandable without relying on color alone.

---

## 14. Analytics and Playtesting

Roblox provides analytics for retention, engagement, acquisition, and monetization. D1, D7, and D30 retention can be used to understand whether players return after their first session. [4][5]

### 14.1 Events to track

At minimum, consider logging:

1. Player joined.
2. Player spawned and gained control.
3. First objective shown.
4. First package picked up.
5. First delivery started.
6. First obstacle reached.
7. First delivery completed.
8. First reward granted.
9. Second delivery started.
10. Island or progression milestone unlocked.

### 14.2 Metrics to review

- Time from joining to first meaningful action.
- Percentage reaching the first package.
- Percentage completing the first delivery.
- Percentage starting a second delivery.
- First-session retention at key time marks.
- Average session time, interpreted alongside completion and retention.
- D1, D7, and D30 retention as data becomes available.
- Contract completion and failure rates.
- Solo versus co-op participation and completion.
- Device/platform performance and drop-off.
- Purchase conversion and revenue only after monetization is introduced.

### 14.3 Playtesting process

- Test with fresh accounts to experience the real new-player flow.
- Include players who did not help develop the game.
- Test on mobile and desktop, not only in Studio on the developer's machine.
- Observe players without explaining every step.
- Record where they hesitate, misunderstand, fail, or quit.
- Change one major onboarding or gameplay issue at a time where possible.
- Re-test after significant changes.

Do not use a single Reddit post or a tiny sample as a universal benchmark. Our own playtests and analytics should guide decisions.

---

## 15. Development Roadmap

The order below is intentional: validate the smallest fun experience before building large systems.

### Phase 0 — Pre-production

- Confirm the project scope and design pillars.
- Sketch the headquarters and starter island layout.
- Define the standard delivery flow.
- Decide initial controls for mobile, PC, and supported controller input.
- Identify technical risks for package physics and multiplayer.
- Create a small greybox map.

**Exit condition:** The team can explain the core loop and has a practical prototype scope.

### Phase 1 — Core gameplay prototype

- Basic player movement and interaction.
- Package pickup, carrying, dropping, and recovery.
- One complete delivery contract.
- One destination and simple scoring.
- A small set of obstacles.
- Basic delivery result and reward.

**Exit condition:** A player can complete a delivery loop and find the physical interaction enjoyable.

### Phase 2 — Multiplayer and co-op

- Test several players handling packages at once.
- Add a simple cooperative delivery.
- Tune physics/network behavior.
- Add party or matchmaking flow if needed.
- Ensure solo play remains viable.

**Exit condition:** Multiplayer improves the experience without causing frequent desync, griefing, or confusing objectives.

### Phase 3 — Hub, onboarding, and progression

- Build the first version of Courier Headquarters.
- Add delivery board and route selection.
- Add first-session onboarding prompts.
- Add coins and courier XP/reputation.
- Add a small set of earnable cosmetics.
- Implement basic saving.

**Exit condition:** New players can join, understand the game, complete a delivery, earn a reward, and start another one.

### Phase 4 — Closed playtest and refinement

- Playtest with friends and external testers.
- Measure the opening funnel and mission completion.
- Fix major mobile and multiplayer issues.
- Adjust route difficulty and reward pacing.
- Remove or redesign mechanics that are not fun.

**Exit condition:** Testers consistently understand the game and voluntarily replay it; critical bugs and data-loss risks are addressed.

### Phase 5 — Public soft launch

- Publish a limited but polished experience.
- Monitor retention, performance, feedback, and mission funnel.
- Avoid a large ad spend before the first-session experience is working.
- Prioritize fixes based on player behavior and feedback.

**Exit condition:** The game is stable enough to support ongoing updates and the team understands its main retention problems.

### Phase 6 — Expansion and live operations

Potential additions, in order of demonstrated player interest:

1. More routes and contracts on the starter island.
2. More package behaviors and obstacle variations.
3. Vehicles and vehicle customization.
4. Island 2 with a distinct gameplay identity.
5. Seasonal events and limited-time contracts.
6. Additional social and customization systems.
7. Further islands and larger progression goals.

Only commit to an update cadence the team can reliably maintain.

---

## 16. Risks and Mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| The game feels generic | Delivery and obstacle games already exist | Make package physics, co-op handling, and funny failures the recognizable identity. |
| Physics becomes frustrating | Unpredictable behavior can feel unfair | Make objectives clear, provide recovery options, tune collisions, and test latency. |
| Mobile controls are difficult | A significant part of Roblox play happens on mobile | Design touch interactions and camera behavior from the prototype stage. |
| The world becomes too large too early | Multiple islands increase art, testing, and technical work | Launch with one island and expand only after validation. |
| Content becomes a treadmill | New maps and objects take ongoing development time | Build reusable systems and use realistic update cadence. |
| Social play blocks solo players | Not everyone joins with friends | Keep the main progression solo-friendly and make co-op optional or clearly labeled. |
| Monetization harms trust | Pay-to-win or forced purchases can undermine the experience | Focus on cosmetic value and preserve complete core gameplay for free players. |
| Early marketing hides design problems | More players do not fix weak retention | Improve onboarding and core gameplay before investing heavily in acquisition. |

---

## 17. Scope Guardrails

To protect the project from feature creep:

- Do not build all islands before the first island is fun.
- Do not build a huge open world just to make the game look large.
- Do not add complex vehicles before the carrying and delivery loop works.
- Do not add dozens of package types before a few are balanced.
- Do not add trading, crafting, pets, combat, or a deep equipment-stat system unless playtesting gives a strong reason.
- Do not prioritize monetization over core gameplay.
- Do not promise weekly updates unless the team can consistently deliver them.

### Separate project note: Legend Summoners

The previously drafted **Legend Summoners** concept is a separate Roblox project and is not part of Delivery Chaos. Its design brief should be preserved independently. It may be revisited as a future project, but its hero collection, summoning, combat, and dungeon systems should not be added to this plan by default.

---

## 18. Open Decisions

These items are intentionally left open for later design and prototyping:

1. **Final title and branding:** Delivery Chaos is a working title.
2. **Visual direction:** low-poly/stylized 3D is a promising performance-friendly direction, but final art direction is not locked.
3. **Exact player count:** decide after network and co-op testing.
4. **Package interaction model:** determine how pickup, carrying, throwing, and cooperative carrying should work on mobile and PC.
5. **Mission structure:** decide whether routes are continuous within the island or loaded as separate mission spaces.
6. **Vehicle role:** decide whether vehicles are core transportation, optional mission tools, or a later expansion.
7. **Island travel:** decide whether travel uses a boat, plane, ferry, portal, or a short transition.
8. **Economy values:** define currency and reward pacing only after missions are playable.
9. **Monetization products:** select products only after players show interest in customization.
10. **Update cadence:** determine based on team capacity and player demand.

---

## 19. Immediate Next Steps

The next development work should be concrete and limited:

1. Draw a simple top-down layout of the main headquarters and one starter delivery route.
2. Define the exact player actions and controls for the first delivery.
3. Greybox the route using basic parts before making polished art.
4. Prototype package pickup, carrying, dropping, and delivery validation.
5. Add no more than three obstacle types.
6. Test the prototype with at least a few people who have not seen the design brief.
7. Write down what confused them and what made them laugh or want another run.
8. Revise the prototype before building additional content.

**The first milestone is not a finished Roblox game. It is one delivery that is fun enough for someone to voluntarily play again.**

---

## 20. Research References

Sources accessed or checked on **23 December 2026**. Roblox documentation and official Roblox reporting should take priority over anecdotal community posts. Reddit posts are included as qualitative examples only; individual developer results are not platform-wide benchmarks.

### Official Roblox sources

[1] Roblox. (2026, December 15). *The 2026 Roblox Replay: What players searched, wore, and watched, and what comes next.* https://about.roblox.com/newsroom/2026/12/the-2026-roblox-replay-what-players-searched-wore-and-watched-and-what-comes-next

[2] Roblox Creator Hub. (n.d.). *Onboarding.* https://create.roblox.com/docs/production/game-design/onboarding

[3] Roblox Creator Hub. (n.d.). *Engagement.* https://create.roblox.com/docs/production/analytics/engagement

[4] Roblox Creator Hub. (n.d.). *Analytics.* https://create.roblox.com/docs/production/analytics

[5] Roblox Creator Hub. (n.d.). *Retention.* https://create.roblox.com/docs/production/analytics/retention

[9] Roblox Creator Hub. (n.d.). *Monetization.* https://create.roblox.com/docs/production/analytics/monetization

### Reddit community discussions

[6] r/robloxgamedev. (2026, October 15). *Need pointers on my recently released game.* Reddit. https://www.reddit.com/r/robloxgamedev/comments/1x6gvd8/need_pointers_on_my_recently_released_game/

[7] r/robloxgamedev. (2026, April 2). *I tracked retention on my Roblox game for 3 months and here's what I found.* Reddit. https://www.reddit.com/r/robloxgamedev/comments/1sakqj4/i_tracked_retention_on_my_roblox_game_for_3/

[8] r/robloxgamedev. (2026, December 20). *Tips on getting players?* Reddit. https://www.reddit.com/r/robloxgamedev/comments/1ypfmqn/tips_on_getting_players/

---

## Document Change Log

| Version | Date | Changes |
|---|---|---|
| 1.0 | 23 December 2026 | Initial master plan created from the Delivery Chaos direction established in discussion. Includes world structure, core loops, Roblox engagement research, MVP, technical direction, monetization principles, roadmap, risks, open decisions, and references. |

