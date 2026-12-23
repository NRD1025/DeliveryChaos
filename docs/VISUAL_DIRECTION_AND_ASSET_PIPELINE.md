# Delivery Chaos — Visual Direction & Asset Production Decisions

**Document type:** Project decision record  
**Status:** APPROVED  
**Scope:** Visual direction, reusable art standards, reference-image workflow, and asset-production pipeline  
**Applies to:** Starter Island and future islands, environments, packages, obstacles, characters, vehicles, and props

---

## 1. Approved Visual Direction

**Delivery Chaos will use a Stylized / Low-poly foundation, with selected Cartoon 3D and Hybrid details.**

The goal is a colorful, readable, playful visual identity that supports physics-based delivery gameplay, distinct island themes, and mobile performance.

This is one consistent global art direction. Individual islands and asset categories may have their own themes and levels of detail, but they must remain recognizably part of Delivery Chaos.

### 1.1 Visual treatment by category

| Category | Approved direction | Application |
|---|---|---|
| Main Courier Headquarters | Hybrid | A stylized foundation with selected additional detail |
| Starter Island | Stylized / Low-poly | Colorful, readable coastal starter environment |
| Industrial Island | Hybrid | Stylized environment with more detailed industrial props and machinery |
| Frost Island | Stylized with detailed effects | Low-poly environment with expressive ice, snow, and atmospheric effects |
| Sky Island | Stylized / Low-poly | Clear silhouettes, readable floating structures, and simple forms |
| Packages | Cartoon 3D | Recognizable silhouettes, exaggerated proportions, and readable details |
| Vehicles | Hybrid | Stylized overall shape with selected detailed components |
| Obstacles | Stylized with clear visual indicators | Their function, movement, and hazard areas must be easy to understand |
| Characters | Classic Roblox-inspired | Must remain compatible with Roblox character proportions and presentation |

These category choices are approved art-direction guidance. They do not require every listed category to be produced during the first playable milestone.

### 1.2 Art-direction principles

The visual identity should support these priorities:

1. **Physics readability:** Players should be able to understand packages, obstacles, hazards, and movement at a glance.
2. **Mobile-first performance:** Avoid unnecessary geometric and texture complexity.
3. **Distinct islands:** Each island should have a recognizable environmental theme while retaining the shared Delivery Chaos identity.
4. **Funny, readable gameplay:** Visual clarity and playful presentation are more important than realism.
5. **Gameplay before decoration:** The delivery experience must be enjoyable before visual polish, rewards, unlocks, or purchases are expanded.

### 1.3 Suggested visual balance

The following proportions are creative guidance, not technical requirements:

- **70% Stylized / Low-poly:** Terrain, buildings, vegetation, platforms, and general environments.
- **20% Cartoon 3D:** Packages, interactive objects, and exaggerated obstacles.
- **10% Semi-realistic detail:** Selected materials, lighting, water, and environmental effects.

These proportions should not be treated as strict asset-count or polygon-budget rules.

---

## 2. Approved AI and 3D Production Workflow

The approved workflow separates visual direction, 3D asset production, Roblox integration, and quality review.

### 2.1 ChatGPT — Visual direction and reference creation

ChatGPT will assist with:

- Maintaining and applying the Delivery Chaos visual direction.
- Creating a reusable Visual Design Bible and asset-specific prompts.
- Generating visual reference sheets for selected assets.
- Producing front, back, side, and three-quarter angled reference views.
- Describing approximate dimensions, colors, materials, silhouettes, and important construction details.
- Reviewing generated references for consistency with the approved art direction.

Generated reference images are visual guidance, not exact engineering blueprints. Different views may contain inconsistencies; the 3D modeler must reconcile them before treating the design as final geometry.

### 2.2 Claude Code + Blender — 3D asset production

Claude Code is the primary development assistant and may help create Blender assets through Blender Python scripts or an appropriate Blender integration.

The intended workflow is to:

- Use approved reference images as modeling guidance.
- Construct and refine 3D geometry.
- Apply appropriate materials and textures.
- Organize object names and model hierarchy.
- Prepare assets for export and Roblox import.
- Report technical limitations and required manual steps.

**Connection and capability status:** Direct Claude-to-Blender control is not yet confirmed. The actual Blender workflow or integration must be checked before relying on automated Blender operations.

### 2.3 Claude Code + Roblox Studio — Game integration

Roblox Studio is the target environment for the game.

Claude Code may assist with:

- Importing approved assets.
- Positioning and organizing models.
- Configuring collision and gameplay-related properties.
- Checking how assets appear in the actual environment.
- Testing performance and visual readability.

Studio changes must remain within the scope explicitly approved for each task.

### 2.4 ChatGPT + user — Quality control and approval

ChatGPT will help review:

- Visual references.
- Model consistency with the Visual Design Bible.
- Whether an asset fits the island and gameplay purpose.
- Whether important silhouettes and hazard indicators are readable.
- Whether a proposed change expands or alters approved scope.

The user retains approval authority over major visual and implementation decisions.

---

## 3. Reusable Visual Design Bible

A permanent **Delivery Chaos Visual Design Bible** will be established as the shared visual standard for future asset and island production.

It should define:

| Standard | What it controls |
|---|---|
| Global art direction | Overall visual identity and stylistic boundaries |
| Shape language | Rounded, angular, exaggerated, or simplified forms |
| Color system | Primary, secondary, and accent colors |
| Materials | Visual treatment of wood, metal, stone, fabric, plastic, and other surfaces |
| Lighting | Consistent environmental presentation |
| Detail level | Appropriate geometric and surface-detail complexity |
| Scale conventions | Relative dimensions and proportions of objects |
| Character proportions | Compatibility with Roblox characters |
| Asset construction | Modeling, naming, hierarchy, and export expectations |
| Performance rules | Mobile-conscious geometry, textures, and effects |

The Visual Design Bible is intended to be reusable. It should not be rewritten from scratch for every island or asset.

### 3.1 Reusable prompt structure

The master art direction will serve as the foundation for narrower prompts:

- **Island Design Prompt:** Starter Island, Industrial Island, Frost Island, Sky Island, and future islands.
- **Asset Design Prompt:** Trees, buildings, packages, vehicles, props, and decorations.
- **Obstacle Design Prompt:** Platforms, hazards, machinery, and interactive obstacles.
- **Character Design Prompt:** Couriers, outfits, accessories, and character-related visuals.

All derived prompts must preserve the approved global visual identity unless the user explicitly approves a change.

---

## 4. Visual Reference Sheet Standard

For important assets, the preferred reference format is a multi-view sheet containing:

1. Front view.
2. Back view.
3. Left or right side view.
4. Three-quarter angled view.

Where useful, a reference sheet may also include:

- Approximate dimensions.
- Main color palette.
- Material descriptions.
- Important geometric details.
- Special construction requirements.
- Notes about moving parts, collision-sensitive areas, or gameplay readability.

Reference views should depict the same asset consistently. If generated views disagree, the discrepancy must be resolved during design review or modeling rather than silently choosing incompatible geometry.

Not every minor prop needs a four-view sheet. The level of reference detail should be proportional to the asset's importance and complexity.

---

## 5. Approved Production Order

The visual asset workflow must support the playable prototype rather than delay it.

The agreed order is:

| Stage | Work |
|---|---|
| Phase 1A | Claude inspects the approved project documents and proposes the Starter Island blockout |
| Phase 1B | Review and approve the blockout layout |
| Phase 1C | Construct the graybox environment using simple Roblox geometry |
| Phase 1D | Test the route, movement space, obstacle placement, and environment dimensions |
| Phase 1E | Establish the detailed Visual Design Bible and create selected asset references |
| Phase 1F | Produce and integrate selected Blender assets |
| Later phases | Reuse the same design system for additional islands and asset categories |

The Visual Design Bible may be refined as production reveals practical needs, but the initial blockout must not be held up by producing a complete decorative asset library.

### 5.1 Blockout versus visual production

During the initial blockout, use simple geometry and placeholder objects for:

- Terrain and paths.
- Buildings and the depot.
- Platforms and gaps.
- The moving platform.
- The sweeping bar.
- Water boundaries.
- Other route-defining structures.

Detailed trees, buildings, decorative props, textures, and visual effects can be produced after the layout has been reviewed and tested.

---

## 6. Future Island Consistency

Future islands should retain the same global Delivery Chaos art direction while expressing their own environmental identity.

The intended direction is:

- **Starter Island:** Colorful, stylized coastal environment.
- **Industrial Island:** Hybrid industrial environment.
- **Frost Island:** Stylized frozen environment with expressive environmental effects.
- **Sky Island:** Stylized floating-island environment.

These are visual-direction decisions, not authorization to begin building those islands now.

When a new island is planned, its island-specific prompt should inherit the Visual Design Bible and define only the theme-specific requirements.

---

## 7. Approval Boundaries and Status

The following decisions are **APPROVED**:

- Stylized / Low-poly as the global foundation.
- Selected Cartoon 3D and Hybrid details.
- The category-specific visual treatments in Section 1.1.
- ChatGPT for visual references and design consistency.
- Claude Code with Blender as the intended 3D production workflow, subject to confirming the actual integration.
- Roblox Studio as the asset integration and game-testing environment.
- A reusable Visual Design Bible and derived prompt structure.
- Four-view reference sheets as the preferred format for important assets.
- Starter Island blockout before detailed decorative asset production.

The following are **NOT yet confirmed or authorized**:

- A specific paid or free 3D asset-generation service.
- A working direct Claude-to-Blender integration.
- Exact polygon, texture, material, or performance budgets.
- Final dimensions for every asset.
- Production of a complete asset library.
- Construction of additional islands.
- Any change to the approved gameplay or technical scope.

These matters should be resolved only when needed for the relevant production task.

---

## 8. Governing Rule

**Gameplay and readability come first. Visual consistency comes second. Decorative complexity comes only when it supports the experience.**

Every new island, asset, obstacle, character, and prop should follow the Delivery Chaos Visual Design Bible. New visual ideas may be proposed, but changes to this approved direction require the user's approval.

This document records the approved visual and asset-production direction. It does not replace the Master Plan, First Delivery Spec, World Layout, or Technical Blueprint, and it does not authorize construction by itself.
