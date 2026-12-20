# GateCraft — Digital Logic Schematic Workbench

**Script Wars 2026 · Task 05 (`gatecraft`)**  
Pure Vanilla HTML5, CSS3, and ES6+ JavaScript digital logic simulator featuring a **Vellum & Graphite** minimal drafting-table UI (zero neon shades), feedback-safe double-buffered tick simulation, clean graph wiring, JSON import/export, `localStorage` auto-save, presets, Clock Pulse, Undo/Redo, and a live square-wave Timing Diagram.

> **Live Demo:** Enable GitHub Pages (`Settings → Pages → Deploy from branch: main / (root)`) or import this repository into Vercel after pushing.

---

## Screenshots

### SR-Latch (NOR) Feedback Circuit & Live Waveforms
![GateCraft SR-Latch Preset](screenshots/sr-latch.png)

### Half Adder (XOR + AND)
![GateCraft Half Adder Preset](screenshots/half-adder.png)

### Ring Oscillator & Clock Pulse (Clean Feedback Loop Routing)
![GateCraft Ring Oscillator Preset](screenshots/ring-oscillator.png)

---

## Features & Design Direction

- **Vellum & Graphite Minimal UI (Non-Neon)**: Warm drafting vellum grid (`#f4f1ea`) with `24px` snap dots and `120px` major lines, matte botanical pine (`#0e7c5b`) for HIGH (`1`), drafting graphite (`#a5adb6`) for LOW (`0`), and warm Braun ochre (`#c85a17`) for active selection and wire previews. Typography pairs `Space Grotesk`, `IBM Plex Sans`, and `IBM Plex Mono` (`tabular-nums`).
- **Effortless Placement & Wiring**:
  - **Click-to-place OR drag-and-drop** components from the compact sidebar (with a dashed ghost preview) onto the fixed `1600×1000` grid.
  - **Click-to-wire OR drag-to-wire** from any output pin to any input pin; valid `.pin-in` targets illuminate softly while wiring.
  - **Smart feedback wire routing** ([`computeBezierPath`](index.html#L1860-L1872)): backward loops route cleanly beneath gate cards instead of disappearing straight behind them.
  - **Double-click any component label** to rename inline (no native `prompt()`), and click any wire to delete it.
- **Full Component Suite**: `Toggle Input`, `Clock Pulse`, `LED Output`, `AND`, `OR`, `NOT`, `XOR`, `NOR`, and `NAND`.
- **Feedback-Safe Double-Buffered Tick Engine**: Play/Pause, Single-Step, and adjustable Tick Speed (`1–20 Hz`) with live tick counter. Simulates stateful SR-Latches and Ring Oscillators reliably with zero recursion or stack overflows.
- **Persistence, History & Presets**: JSON Export/Import, automatic `localStorage` saving (`gatecraft_lite_autosave_v1`), 40-step Undo/Redo (`Ctrl+Z` / `Ctrl+Y`), and 3 one-click presets (`SR-Latch`, `Half Adder`, `Ring Oscillator`).
- **Collapsible Live Timing Diagram**: Renders rolling 40-tick square-wave waveforms for inputs, clocks, LEDs, and the currently selected gate on a matching warm-ivory `<canvas>`.
- **Security & Robustness**: XSS-safe gate labels (`textContent` + `<template>` for static SVG icons), `CSS.escape()` on all dynamic selectors, inline SVG favicon, and clean interval teardown on `beforeunload`.

---

## Double-Buffered Simulation Loop & JSON Schema

### State Structures
- `state.gates`: `Map<gateId, GateObject>` — `{ id, type, label, x, y, inputPinIds, outputPinId, value, clockPeriod, clockCounter }`
- `state.wires`: `Map<wireId, WireObject>` — `{ id, fromGateId, fromPinId, toGateId, toPinId, value }`
- `state.inputWireIndex`: `Map<inputPinId, WireObject>` — O(1) lookup enforcing at most one driver per input pin

### JSON Schema (`schemaVersion: 1`)
Produced by [`serializeCircuit`](index.html#L1417-L1440) and validated by [`loadCircuitData`](index.html#L1468-L1530):

```json
{
  "schemaVersion": 1,
  "app": "GateCraft-Lite",
  "exportedAt": "2026-12-20T15:25:00.000Z",
  "gates": [
    {
      "id": "g1",
      "type": "INPUT",
      "label": "R",
      "x": 96,
      "y": 120,
      "value": 0,
      "clockPeriod": 2
    }
  ],
  "wires": [
    {
      "id": "w1",
      "fromGateId": "g1",
      "fromPinId": "g1:out:0",
      "toGateId": "g3",
      "toPinId": "g3:in:0",
      "value": 0
    }
  ]
}
```

---

## `05_README_QUESTIONS.MD` Answers

### Question 01
> *Open your `stepSimulation` function and walk me through two ticks of an SR-Latch using your actual variables. What would break in your code if you updated the wire values directly instead of using a second buffer?*

In [`stepSimulation`](index.html#L1349-L1371), every tick executes in two strictly separated phases using `nextStates` as the second buffer:

```js
function stepSimulation(gates, inputWireIndex, wires) {
  const nextStates = new Map();

  // Phase 1: Read from previous tick buffer
  for (const gate of gates.values()) {
    const inputs = gate.inputPinIds.map((pinId) => inputWireIndex.get(pinId)?.value ?? 0);
    nextStates.set(gate.id, evaluateGate(gate, inputs));
  }

  // Phase 2: Commit new states and propagate to outgoing wires
  for (const [gateId, outputVal] of nextStates) {
    const gate = gates.get(gateId);
    if (gate) {
      gate.value = outputVal;
      propagateFromGate(gateId, outputVal, wires);
    }
  }

  state.tickCount += 1;
  recordTimingSample();
  updateVisualStates();
  renderTimingDiagram();
}
```

#### Two-tick walkthrough on the SR-Latch preset (`g1=R`, `g2=S`, `g3=NOR 1`, `g4=NOR 2`, `g5=Q`, `g6=Q'`)
Starting from latched state `Q=1, Q'=0` (`g3=1, g4=0, w3=1, w4=0, w5=1, w6=0`), the user flips **`R` (`g1`) to `1`** (so `w1=1, w2=0`):

- **Tick 1**
  - *Phase 1 (reads frozen previous-tick wires from `inputWireIndex`)*:
    - `g3` (`NOR 1`) reads `[w1=1, w4=0]` → `evaluateGate` returns `0` → `nextStates.set('g3', 0)`.
    - `g4` (`NOR 2`) reads `[w3=1, w2=0]` → `evaluateGate` returns `0` → `nextStates.set('g4', 0)`. *(Notice `g4` still sees the old `w3=1` during Tick 1!)*
    - `g5` (`Q`) reads `[w5=1]` → `nextStates.set('g5', 1)`.
    - `g6` (`Q'`) reads `[w6=0]` → `nextStates.set('g6', 0)`.
  - *Phase 2 (commits `nextStates`)*:
    - `g3.value = 0` → `propagateFromGate('g3', 0, wires)` sets `w3=0, w5=0`.
    - `g4.value = 0` → `propagateFromGate('g4', 0, wires)` sets `w4=0, w6=0`.
- **Tick 2**
  - *Phase 1*:
    - `g3` (`NOR 1`) reads `[w1=1, w4=0]` → `nextStates.set('g3', 0)`.
    - `g4` (`NOR 2`) reads `[w3=0, w2=0]` → `nextStates.set('g4', 1)`.
    - `g5` (`Q`) reads `[w5=0]` → `nextStates.set('g5', 0)`.
    - `g6` (`Q'`) reads `[w6=0]` → `nextStates.set('g6', 0)`.
  - *Phase 2*:
    - `g4.value = 1` → `w4=1, w6=1`; `g5.value = 0` (`Q` turns LOW). *(On Tick 3, `g6` latches `Q'=1` and the latch settles cleanly at `Q=0, Q'=1`.)*

#### What would break without `nextStates`
If Phase 1 wrote directly into `wires` via `propagateFromGate` as each gate was visited, the simulation would suffer an **iteration-order-dependent race condition**: because `g3` precedes `g4` in `state.gates`, updating `w3` from `1` to `0` immediately would cause `g4` to see `w3=0` *inside the very same tick* and jump straight to `1` before `g3` finished its transition — while deleting and re-adding `g3` (changing `Map` insertion order so `g4` precedes `g3`) would produce completely different tick timing and false glitches. In an odd-length feedback loop like the 3-NOT Ring Oscillator, in-place mutation causes multiple inversions to collapse unpredictably inside a single tick instead of advancing one gate delay per tick.

---

### Question 02
> *When I delete a gate that has 3 wires attached, show me everything you clean up in your state and on the screen. Also, after I import a saved JSON file and place a new gate, how do you stop its ID from clashing with the imported ones?*

#### Cleanup in [`deleteGate`](index.html#L1593-L1628)
1. **Guard & Undo Snapshot**: Returns early if `!state.gates.has(gateId)`, then calls `pushUndoSnapshot()` so the deletion and all attached wires can be restored atomically with `Ctrl+Z`.
2. **Active wiring cancel**: If `state.wiringSource.gateId === gateId`, calls `cancelWiring()` to clear the amber preview path and source pin highlight.
3. **Every attached wire (incoming and outgoing)**: Iterates over `Array.from(state.wires.entries())`; for each wire where `wire.fromGateId === gateId || wire.toGateId === gateId`:
   - `state.wires.delete(wireId)` — removes the wire edge from the graph.
   - `state.inputWireIndex.delete(wire.toPinId)` — removes the pin driver index entry so downstream/upstream pins accept new wires cleanly.
   - `wireLayer.querySelector(\`[data-wire-id="${CSS.escape(wireId)}"]\`)?.remove()` — removes the `<g class="wire-group">` SVG element from the screen.
4. **Gate state, DOM, selection & history**:
   - `state.gates.delete(gateId)` — removes the gate node from the graph.
   - `nodeLayer.querySelector(\`[data-gate-id="${CSS.escape(gateId)}"]\`)?.remove()` — removes the `.gate-node` card from the screen.
   - Clears `state.selectedGateId = null` if this gate was selected.
   - `state.timingHistory.delete(gateId)` — removes its waveform history series.
5. **Sync & re-render**: Calls `persistAutoSave()`, `updateVisualStates()`, and `renderTimingDiagram()`.

*(On the SR-Latch preset, deleting `g3` (`NOR 1`) removes all 4 of its connected wires `w1, w3, w4, w5` and leaves only `w2` and `w6` intact — zero dangling references.)*

#### Preventing ID collisions after JSON import
After [`loadCircuitData`](index.html#L1468-L1530) loads all imported gates and wires, it calls [`syncIdCounters`](index.html#L1255-L1275):
- Scans every key in `state.gates` matching `/^g(\d+)$/`, finds `maxGate`, and sets `state.nextGateNum = maxGate + 1`.
- Scans every key in `state.wires` matching `/^w(\d+)$/`, finds `maxWire`, and sets `state.nextWireNum = maxWire + 1`.

When placing a new gate, [`allocateGateId`](index.html#L1277-L1283) also loops `while (state.gates.has(candidate))` before returning — guaranteeing zero ID collisions even if an imported JSON file contains arbitrary high IDs like `"g10"` (next gate becomes `"g11"`) or custom string IDs like `"custom.1"`.

---

## `USER_STORIES.CHK` Status

- [x] Render a clean fixed-grid circuit workspace using pure DOM/SVG (zero external libraries).
- [x] Support placing (click OR drag), dragging, renaming, and deleting `AND`, `OR`, `NOT`, `XOR`, `NOR`, `NAND`, `Toggle Input`, `Clock Pulse`, and `LED Output`.
- [x] Connect output pins to input pins (click-to-wire OR drag-to-wire) and delete individual wires on click.
- [x] Visually distinguish HIGH (`1`) and LOW (`0`) signal states on wires, pins, gates, and LEDs in real time (minimal matte botanical pine vs. drafting graphite palette).
- [x] Double-buffered tick simulation loop with Play, Pause, Single-Step, and adjustable tick speed (`1–20 Hz`).
- [x] Simulate feedback circuits (`SR-Latch` and 3-NOT `Ring Oscillator`) without stack overflow or freezing.
- [x] Cleanly delete all attached wires whenever a gate is removed from the board.
- [x] Include 3 one-click demo presets (`SR-Latch`, `Half Adder`, `Ring Oscillator`).
- [x] Export/import circuits as JSON files and auto-save to `localStorage`.
- [x] *(Optional)* Includes **all three**: Clock Pulse component, 40-step Undo/Redo, and live 40-tick square-wave Timing Diagram.
- [x] Zero console errors across wiring, deletion, feedback ticking, and JSON import/export (XSS-safe labels + inline SVG favicon).
- [x] Documented tick engine and JSON schema, answered Q1/Q2 with exact line links, and included 3 screenshots.

---

## Running Locally

Open `index.html` directly in any modern browser — no build step, bundler, or external JavaScript dependencies required.
