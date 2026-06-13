# CityPulse — Person A Plan (Frontend & 3D Scene)

> Detailed, step-by-step build plan for **Person A**. This file expands the Person A
> section of `TeamExecutionPlan.md` into actionable tasks and folds in the
> **Dynamic Scene System** architecture change.
>
> Where this file disagrees with `SCHEMA.md`, **`SCHEMA.md` wins** (frozen at 13:00).
> The agent→frontend transport is **CoAgent shared state** per `AGUI_PIPE.md` —
> never the old `useCopilotAction("updateZoneRisk")` channel.

---

## 0. Your role in one paragraph

You own **everything the judges see**: the 3D scene, the materialisation animation,
the zone/node click → detail card, the sidebar, the layout, the polish. Your north
star: when Person B streams the first piece of agent state over AG-UI, your 3D scene
must respond. That integration point is the whole product.

**The headline change vs. the old plan:** the 3D scene is **no longer a fixed city
grid**. The agent now decides *what kind of 3D scene to render* based on the query, by
emitting a **blueprint** object. You render a `DynamicScene` router that switches
between scene components on `blueprint.scene_type`. This is the core A2UI mechanic and
it is what wins the "creative use of Gen UI + A2UI" judging criterion.

---

## 1. Architecture change: Dynamic Scene System

### 1.1 What changes

- Instead of always rendering `CityGrid`, you render a **`DynamicScene`** component.
- `DynamicScene` reads a **`blueprint`** object from the Zustand store and switches
  between scene components based on `blueprint.scene_type`.
- Person B **generates** the blueprint; you **consume** it. You do not invent scene
  structure on the frontend — you render whatever the agent emits.

### 1.2 What stays identical (do NOT rebuild these)

The materialisation animation, the zone/node click handler, the detail cards, the
sidebar, the progress bar, the scenario switcher — **all stay**. The only structural
change is: `CityGrid` becomes **one of several possible scenes**, selected by the agent.

### 1.3 The demo moment this creates

- Type **"London flooding"** → city grid builds itself zone by zone.
- Type **"UK power grid resilience"** → scene dissolves, a **network graph** assembles
  itself node by node.

Same input box. Completely different 3D interface. The agent chose what to render.
**That is A2UI.**

### 1.4 The blueprint contract (you consume this)

```json
{
  "scene_type": "city_grid",
  "title": "London — Flooding Risk",
  "camera_preset": "isometric",
  "nodes": [
    {
      "id": "node_1",
      "label": "Drax Power Station",
      "type": "hub",
      "risk_score": 0.75,
      "position": { "x": -4, "y": 0, "z": -2 },
      "size": 1.2
    }
  ],
  "connections": [
    { "from": "node_1", "to": "node_2", "risk_score": 0.3 }
  ]
}
```

TypeScript types to add (e.g. `lib/types.ts`):

```ts
export type SceneType = "city_grid" | "network_graph";

export interface SceneNode {
  id: string;
  label: string;
  type: string;                 // e.g. "hub", "zone"
  risk_score: number;           // 0.0–1.0 — drives colour via shared scale
  position: { x: number; y: number; z: number };
  size: number;
}

export interface SceneConnection {
  from: string;                 // SceneNode.id
  to: string;                   // SceneNode.id
  risk_score: number;           // 0.0–1.0
}

export interface SceneBlueprint {
  scene_type: SceneType;
  title: string;
  camera_preset: string;        // e.g. "isometric"
  nodes: SceneNode[];
  connections: SceneConnection[];
}
```

> **Colour scale stays the canonical one** from `SCHEMA.md` §2 — `risk_score` maps to
> the same green/amber/red/deep-red bands as zone `score`. Reuse the single
> `getRiskColour(score)` helper for both zones and nodes so the two scenes look like
> one product.

### 1.5 Store additions (Zustand)

Add to `lib/cityStore.ts`:

```ts
blueprint: SceneBlueprint | null;
setBlueprint: (blueprint: SceneBlueprint) => void;
```

```ts
blueprint: null,
setBlueprint: (blueprint) => set({ blueprint }),
```

### 1.6 The `renderScene` CopilotAction (you add this)

This is the one action the agent calls to choose the scene and seed its structure:

```tsx
useCopilotAction({
  name: "renderScene",
  description: "Agent calls this to set the scene type and initial structure",
  parameters: [
    { name: "blueprint", type: "object", description: "Full scene blueprint JSON" },
  ],
  handler: ({ blueprint }) => {
    useCityStore.getState().setBlueprint(blueprint);
  },
});
```

> Note on transports: zone **score streaming** (the staged build) continues to flow via
> **CoAgent shared state** per `AGUI_PIPE.md` / `SCHEMA.md` §4. `renderScene` only sets
> the *structure* of the scene (which nodes exist, where, and the connections). Confirm
> with Person B at schema-coordination time how the blueprint + streamed scores combine
> (see §3.3). Do not regress to driving zone updates through `useCopilotAction`.

### 1.7 The DynamicScene router

```tsx
// components/DynamicScene.tsx
import CityGridScene from "./scenes/CityGridScene";
import NetworkGraphScene from "./scenes/NetworkGraphScene";
import EmptyState from "./scenes/EmptyState";
import { useCityStore } from "@/lib/cityStore";

export default function DynamicScene() {
  const blueprint = useCityStore((s) => s.blueprint);
  if (!blueprint) return <EmptyState />;

  if (blueprint.scene_type === "city_grid")
    return <CityGridScene blueprint={blueprint} />;
  if (blueprint.scene_type === "network_graph")
    return <NetworkGraphScene blueprint={blueprint} />;
  return null;
}
```

`CityCanvas` keeps the `<Canvas>`, lights, fog, and `OrbitControls`; its **internals**
(the single `<CityGrid />`) are replaced by `<DynamicScene />`.

---

## 2. Phase-by-phase task list

Use the same timeline as `TeamExecutionPlan.md`. Each phase has a checkpoint. Tick
items as you go.

### Phase 1 — 11:30–12:00 · Project bootstrap (30 min)

- [ ] `cd frontend && npm install @react-three/fiber @react-three/drei three @react-spring/three zustand`
- [ ] `npm install @copilotkit/react-core @copilotkit/react-ui`
- [ ] Create `app/layout.tsx` with the `CopilotKit` provider (`runtimeUrl="/api/copilotkit"`).
- [ ] Create `app/page.tsx` split layout — left flex-1 = `CityCanvas`, right 380px = `AgentSidebar`.
- [ ] Create `lib/cityStore.ts` Zustand store (zones keyed by `ZONE_IDS`, `selectedZone`,
      `isResearching`, `setSelectedZone`, `resetZones`, etc.).
- [ ] Add `lib/types.ts` with the `SceneBlueprint` / `SceneNode` / `SceneConnection`
      types from §1.4.
- [ ] Add `blueprint` + `setBlueprint` to the store (§1.5).
- **Checkpoint 11:45:** `npm run dev` serves a page, no console errors.

### Phase 2 — 12:00–13:00 · Static 3D scaffold (60 min)

- [ ] `components/CityCanvas.tsx`: `<Canvas>` with camera `[12,14,12]`/fov 45, dark
      background `#0a0a1a`, ambient + directional light, fog, and **locked**
      `OrbitControls` (`enablePan/Zoom/Rotate={false}`).
- [ ] **Render `<DynamicScene />` inside the Canvas** (not `<CityGrid />` directly).
- [ ] `components/scenes/EmptyState.tsx`: subtle placeholder shown when `blueprint` is
      null (e.g. faint ground plane + "Type a city and a scenario" hint via drei `<Html>`).
- [ ] Build `components/RiskZone.tsx` (seeded-random buildings, `@react-spring/three`
      materialisation on `visible`, click → `setSelectedZone`, hover cursor).
- [ ] Add the shared `getRiskColour(score)` helper (green `#4ade80` / amber `#fb923c` /
      red `#f87171` / deep-red `#dc2626`) per `SCHEMA.md` §2 — used by zones **and** nodes.
- **Checkpoint 13:00:** A scene renders. With a hardcoded `city_grid` blueprint in the
      store, 9 zones show; camera locked; clicking a zone logs its id.

### Phase 3 — 13:00–13:15 · Schema lock + scene coordination

- [ ] Sit with Person B and C. Confirm `CityAgentState` field names/types (`SCHEMA.md` §3).
- [ ] **Additionally** agree the blueprint↔scores contract (this is new, additive to the
      frozen schema): how a streamed `zone_risks`/node score maps onto a blueprint node
      (`node.id` ↔ `zone_id`), and whether `renderScene` fires once up-front then scores
      stream, or scores ride inside subsequent blueprint emissions. Write the agreed
      answer into §3.3 so both sides build to it. Do not start Phase 4 until agreed.

### Phase 4 — 13:15–15:30 · Wire agent data via CoAgent shared state (135 min)

> Use the **CoAgent shared-state** pattern from `AGUI_PIPE.md`. The
> `useCopilotAction("updateZoneRisk")` + `setTimeout` stagger in the old TeamPlan is
> **superseded** — do not use it for zone scores.

- [ ] `lib/useCityAgent.ts`: `useCoAgent<CityAgentState>({ name: "citypulse_agent", initialState })`,
      `useEffect` mirroring `state` into Zustand via `syncFromAgent`.
- [ ] In `cityStore.ts`, add `syncFromAgent(s: CityAgentState)` that sets `city`,
      `scenario`, `isResearching` (status `researching|scoring`), and rebuilds `zones`
      from `s.zone_risks` (present in array ⇒ `visible: true`). Remove per-zone
      `updateZone`/`startResearch`/`researchComplete` actions.
- [ ] Add the **`renderScene`** `useCopilotAction` (§1.6) so the agent can pick the scene.
- [ ] `app/api/copilotkit/route.ts`: `CopilotRuntime` with `remoteActions` pointing at
      `${NEXT_PUBLIC_API_URL}/copilotkit`.
- [ ] Mount `useCityAgent()` once (e.g. in `AgentSidebar`) so the subscription is live.
- [ ] `components/ResearchProgress.tsx`: live "Researching {city} — {scenario}", pulse
      dot while researching, `scored/9` progress bar from `zones`.
- **Checkpoint 15:30:** Agent emits `renderScene` → correct scene mounts. Agent appends
      `zone_risks` with 800ms gaps → zones/nodes materialise one by one with correct
      colours. **No frontend stagger** — backend timing is the single clock.

### Phase 5 — 15:30–16:30 · Build the two priority scenes

Build in this order.

#### Scene 1 — `components/scenes/CityGridScene.tsx` (refactor, ~30 min)

- [ ] Accept `blueprint: SceneBlueprint` as a prop.
- [ ] Drive zone **positions** from `blueprint.nodes[i].position` (and labels/size) instead
      of the hardcoded `ZONE_LAYOUT`. Keep ground plane, grid lines, and `RiskZone`.
- [ ] Drive zone **colour** from the streamed score (shared state) using the canonical
      `getRiskColour` — using the agreed `node.id ↔ zone_id` mapping from §3.3.
- [ ] Keep the materialisation animation and click→`setSelectedZone` behaviour intact.
- This is a **refactor, not a rebuild** — ~30 minutes.

#### Scene 2 — `components/scenes/NetworkGraphScene.tsx` (new, after schema lock)

- [ ] Render each `blueprint.nodes[i]` as a **sphere** at its `position`, radius from
      `size`, colour from `risk_score` via the shared `getRiskColour`.
- [ ] Render each `blueprint.connections[i]` as a **tube/line** between the `from` and
      `to` node positions; colour the connection by its `risk_score` (same scale).
- [ ] Reuse the materialisation animation so nodes/edges **assemble one by one** (same
      "drama" as the city grid), driven by streamed state — not a local timer.
- [ ] Click a node → `setSelectedNode`/`setSelectedZone` → same detail-card surface.
- This is the scene that makes judges go *"wait, it rendered something completely
      different."* Build it after schema lock.

- **Checkpoint 16:30:** "London flooding" → city grid. "UK power grid resilience" →
      network graph assembles. Same input box, different interface, agent-chosen.

#### Polish in this window

- [ ] Pulsing emissive for `CRITICAL` nodes/zones via `useFrame`.
- [ ] `components/ScenarioSwitcher.tsx` chips (flooding / power grid / transport / air quality).
- [ ] Camera preset honoured from `blueprint.camera_preset` (e.g. isometric vs. graph view).

### Phase 6 — 15:30+ · A2UI detail cards (real A2UI surface)

> Per `A2UI.md`: the detail card content is the A2UI surface. The agent emits a UI
> **spec** (JSON); you render it through a small registry. Structural UI stays normal React.

- [ ] `components/A2UIRenderer.tsx`: ~40-line recursive renderer with a registry of ~6
      primitives — `Card`, `Badge`, `Metric`, `BulletList`, `SourceLinks`, `Text`.
      Unknown `component` ⇒ return `null` (graceful skip, never crash the scene).
- [ ] Build the 6 primitive components (styled to match the dark theme).
- [ ] Swap `ZoneDetailCard` body to render the spec from `zone.card_spec` (or from a
      `generateZoneCard` action) instead of hand-written JSX. Keep the card shell.
- [ ] Coordinate with Person B/C: they add `build_zone_card_spec(zone) -> dict` (the
      deterministic Python builder is preferred — one less LLM failure point) and attach
      it as `zone.card_spec` in shared state.
- **Fallback (if behind at 17:00):** deterministic spec built in Python, rendered by the
      6-primitive registry. Still real A2UI. **Do not cut A2UI** — it is a scored criterion.

### Phase 7 — 16:30–17:30 · Final polish (60 min)

- [ ] Floating city/title label above the scene via drei `<Html>` (use `blueprint.title`).
- [ ] Subtle particle/fog atmosphere.
- [ ] Smooth progress-bar animation.
- [ ] Verify both scene types + scenario switch on the **demo machine**, not just your laptop.
- [ ] Record a backup screen capture of the full demo path.
- [ ] **DO NOT add new features after 17:30 freeze. Polish only.**

---

## 3. Coordination & contracts

### 3.1 Names that must match
- Agent name: **`citypulse_agent`** on both backend (`LangGraphAgent(name=...)`) and
  frontend (`useCoAgent({ name: "citypulse_agent" })`).
- `CityAgentState` field names/types must equal `SCHEMA.md` §3 byte-for-byte.

### 3.2 Transport rules
- Zone/score updates + research log ⇒ **CoAgent shared state** (`copilotkit_emit_state`).
- Scene selection/structure ⇒ **`renderScene`** action with the blueprint object.
- Never drive zone scores through `useCopilotAction` (wrong channel — see
  `AGUI_PIPE.md` "The mistake we are avoiding").

### 3.3 Blueprint ↔ streamed-scores contract (fill in at schema lock)
> Agreed with Person B at 13:00. **TBD — write the decision here:**
> - Mapping: `SceneNode.id` ↔ `zone_id` is `__________`.
> - Order: `renderScene` fires `__________`, then scores stream via `__________`.
> - Network-graph node scores arrive via `__________`.

---

## 4. Definition of done (Person A)

- [ ] Empty state → typing a query → `renderScene` mounts the correct scene.
- [ ] `city_grid` and `network_graph` both render and **materialise progressively** from
      streamed state (no local stagger).
- [ ] Switching query type switches the scene live (city grid ⇄ network graph).
- [ ] Click a zone/node → A2UI-rendered detail card with score, evidence, sources.
- [ ] Colours follow `SCHEMA.md` §2 in both scenes via one shared helper.
- [ ] Scenario switcher + progress + title label working; camera locked.
- [ ] Demo path verified on the demo machine; backup recording captured.

---

## 5. Quick failure checklist (frontend)

| Symptom | Likely cause |
|---|---|
| Scene never changes | `renderScene` not wired, or blueprint not written to store |
| State stays `idle` | agent `name` mismatch (`citypulse_agent` both sides) |
| Updates once then stop | backend not calling `emit_state` after each mutation |
| Zones/nodes appear all at once | missing `await asyncio.sleep(0.8)` between appends, OR a frontend `setTimeout` stagger sneaked back in |
| Scene crashes on a card | A2UI registry not skipping unknown `component` (must return `null`) |
