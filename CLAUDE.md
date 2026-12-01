# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Overview

SwiftQiskitApp is a SwiftUI front-end for building and running quantum circuits by tapping
gates onto a grid instead of writing code. All quantum simulation (state vectors, gates,
measurement) lives in the `SwiftQiskit` package; this app contributes only the UI and
a small front-end model that replays placed gates onto a `QuantumCircuit`. 

## Relationship to the SwiftQiskit package

This project depends on **`SwiftQiskit` as a remote package**. The library product and module
are both named `SwiftQiskit`. As of `0.2.0` the package also ships a second product,
`SwiftQiskitViews` — a shared, UI-free-Core-preserving SwiftUI library (`BlochVector`,
`CHSHChartView`, and as of `0.3.0` `TensorNetworkView`) also used by the separate
`SwiftQiskitPlaygrounds` repository, added to this target so
`BlochSphereView.swift`/`Bloch3DSphereView.swift`/`BlochDisplayView.swift` can use its
`BlochVector` instead of a locally vendored copy:

```swift
import SwiftQiskit
import SwiftQiskitViews
```

**Editing the package in tandem with this app:** package edits don't reach this app until
they're committed, tagged, and pulled in via File > Packages > Update to Latest Package
Versions. For tandem development, drag a local `../SwiftQiskit` checkout into this project's
workspace — a local package overrides a remote dependency of the same name, restoring instant
edits. Remove the override when done.

## Build, Run & Test

Prefer the `xcode-tools` MCP tools: `BuildProject`, `RunProject`, `RunAllTests`.

- One shared scheme: **`SwiftQiskitApp`**. Its test plan includes all tests (unlike the
  package's `SwiftQiskit` scheme, which has an empty test plan) — no scheme-switching needed.
- Eligible run destinations: **My Mac**, iOS devices/simulators.
- Deployment target 27.0 across macOS/iOS; `SWIFT_VERSION = 5.0`.

## Targets

| Target | Product type | Notes |
|---|---|---|
| `SwiftQiskitApp` | Application | `com.robertgoedman.SwiftQiskitApp`; App Sandbox enabled, read-only user-selected file access |
| `SwiftQiskitAppTests` | Unit Test Bundle | Swift `Testing` framework; 43 tests across 4 files |

## Architecture & data flow

- `ContentView` owns the single source of truth: `@State private var builder = CircuitBuilder(...)`
  and `@State private var armedGate: GateKind?`. Both child layouts share this state so
  switching between regular/compact layouts (e.g. rotating an iPad) doesn't lose the circuit.
- `CircuitBuilder` (`@MainActor @Observable`) keeps its own `[PlacedGate]` record — the
  package's `QuantumCircuit` keeps its operation list private/internal, so there's nothing
  public to inspect or redraw from, and no column metadata at all.
  `buildCircuit()` sorts placed gates by column and replays them onto a fresh `QuantumCircuit`.
  `buildCircuit(throughColumn:)` replays only a prefix (columns `0...throughColumn`, or none
  for `-1`) — the only way to get intermediate states, since `QuantumCircuit`'s own operation
  list is private and can't be stepped.
- `ResultsView.body` calls `builder.buildCircuit().run()` on **every render** — the state
  vector shown is always fresh, not cached.
- `CircuitLayout` is the single geometry source (`center(column:qubit:)`, `wireY(_:)`,
  `wireXRange(columns:)`, `canvasSize(columns:qubits:)`) shared by `CircuitWiresView` (drawn
  first, behind everything) and `CircuitGridView` (interactive cells on top) — so the two
  layers can't drift apart.
- **Results vs. Measurement:** `ResultsView` shows only the state vector; `MeasurementView`
  owns shots, **Measure** and the histogram. On wide windows both are stacked in the right-hand
  pane; below the width threshold they open as sheets. **Measure** calls `builder.measure()` and
  then presents the Measurement sheet.
- **"Display" button** (`CircuitBuilderView`/`CompactBuilderView`) opens `BlochDisplayView` in
  a sheet, mirroring how Results is presented. `BlochVector(_ state:, qubit:)` — imported from
  the package's `SwiftQiskitViews` product — produces a reduced Bloch vector by summing over
  the other qubits' basis configurations (a partial trace) — entangled qubits render with
  `|r| < 1`, a shorter arrow inside the sphere. `BlochSphereView.swift`/`Bloch3DSphereView.swift`
  are this app's own views. Package `0.8.1` also ships public `BlochSphereView` and
  `Bloch3DView` in `SwiftQiskitViews`; the app's types of the same name take precedence
  where both are in scope (adopting or removing the duplicates is a roadmap item in
  `Docs/Todo.md`). The 3D mode's camera math lives in `Bloch3DProjection`, a
  pure struct pulled out of `Bloch3DSphereView` so its perspective projection is unit-testable
  (`Bloch3DProjectionTests.swift`) independent of the `Canvas`/`DragGesture` view code. The
  Tensor mode feeds `builder.buildCircuit()` straight into `TensorNetworkView(TensorNetwork(_:))`
  — both types from the package (`TensorNetwork` in `SwiftQiskit`, the drawing in
  `SwiftQiskitViews`, added in `0.3.0`) — so this app owns no tensor-network code of its own.

## Conventions & gotchas

- **Qubit indexing:** qubit 0 is the most-significant (leftmost) bit — same convention as the
  package.
- **No Combine:** `CircuitBuilder` is `@Observable`, not `ObservableObject`/`@Published`, per
  this project's style rules (avoid Combine; prefer modern Swift concurrency/observation).
  The project sets `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`, so `CircuitBuilder` and its
  test suite (`CircuitBuilderTests`) are both `@MainActor`-isolated.
- **`qubitCount` clamp-and-filter** lives in its own `didSet` on `CircuitBuilder`, written to
  avoid infinite recursion: it only re-assigns `qubitCount` (which would re-trigger `didSet`)
  when the clamped value differs from the current one, and returns immediately after so the
  gate-filtering line runs once, against the already-clamped value. Range is 1...8
  (`CircuitBuilder.minQubits`/`.maxQubits`); shrinking silently drops gates that no longer fit.
- **CX/CY/CZ qubit order:** a CX, CY or CZ `PlacedGate` (all `isControlled`) stores `qubits = controls + [target]`, target always last. A plain CX is `[c, t]`; extra controls are added via the popover on a control dot or the target (`addControl`/`removeLastControl`) and replay through `QuantumCircuit.mcx`. The palette's `GateKind.ccx` (Toffoli) is arming-only: three taps, and `place` stores it as a `.cx` with qubits `[c1, c2, t]` (CY: `cy`/`mcy`, added in package `0.7.0`; CZ: `cz`/`mcz`, which is symmetric, so the target is only a storage convention). SWAP is a plain symmetric two-qubit gate. Shrinking `qubitCount` drops the whole gate if any of its qubits no longer fits.
- **`measure()` is probabilistic** — expect the histogram split to jitter between runs,
  not land on an exact ratio.
- **No persistence, no undo, no drag-and-drop** — see `Docs/Todo.md` for the roadmap.
- Style: 4-space indent, PascalCase types, camelCase members, no force unwrapping.
- **Liquid Glass:** favor Liquid Glass materials wherever the UI supports them — e.g.
  `.glassEffect()`/`GlassEffectContainer` on floating or interactive surfaces (gate palette,
  tiles, popovers, toolbars) instead of plain materials or opaque backgrounds. Consult the
  `xcode-integration:swiftui-whats-new-27` skill or `DocumentationSearch` for current API
  names before using them, since Liquid Glass is newer than training data for older models.

## Testing

- Swift **`Testing`** framework (`import Testing`, `@Test`, `#expect`), not XCTest.
- Run via `RunAllTests` or ⌘U under the `SwiftQiskitApp` scheme — all 43 tests are in its
  test plan (no scheme-switching gotcha, unlike the package).

## Tool hints

When working in Claude Code with Sonnet tools, read-only permission is always granted for
the `SwiftQiskit`, `SwiftQiskitApp` and `SwiftQiskitPlaygrounds` repositories
(`/Users/rob/Projects/Swift/<name>`). Reading and searching them needs no confirmation:

- Read, Grep and Glob, and the `xcode-tools` read tools (`XcodeRead`, `XcodeGrep`,
  `XcodeGlob`, `XcodeLS`).
- Read-only shell commands such as `ls`, `cat`, `git status`, `git log`, `git diff` and
  `git show`.

Edits, state-changing builds, commits and pushes still follow the normal confirmation rules.
Use the siblings freely for reference: `../SwiftQiskit` for what the gates compute and the
public API, `../SwiftQiskitPlaygrounds` for the playground pages the introduction chapters
build on.

## Writing style

The user prefers a sober writing style — plain, measured prose, no hype, no exclamation marks,
no sales-pitch framing. Applies to prose written for this project: `INTRODUCTION.md` chapters,
`Docs/`, `README.md`, commit messages, and PR descriptions.

## Documentation index

- `README.md` — project overview, getting started, features.
- `INTRODUCTION.md` — a 27-chapter introduction to quantum computing (plus a Chapter 0 opener)
  built on this app and the SwiftQiskit playgrounds; each chapter lives in `Docs/Introduction/`.
  Chapters run from qubits and gates through the named algorithms (Deutsch, Grover, the QFT,
  Shor, teleportation, error correction, the CHSH inequality, ...) and on to noise, tomography,
  and VQE;
  `INTRODUCTION.md`'s own table is the single source of truth for each chapter's
  `stub`/`draft`/`done` status. Working on a chapter
  starts by reading `Docs/Introduction/AUTHORING.md` (template, style rules, verification
  workflow) before touching the chapter file itself.
- `Docs/Slides/` — Keynote (`.key`) decks accompanying the introduction chapters; file names
  carry the chapter number, except that `01-Introduction to Quantum Computing.key` belongs to
  Chapter 0 (Chapter 1 has no deck); `05-06-BlochSphere.key` covers Chapters 5 and 6. Binary
  files — edit in Keynote, not as text.
- `Docs/Q&A/` — more advanced background notes beyond the chapters' scope, one topic per
  Markdown file (currently `CliffordGates.md`). Same sober style as the chapters.
- `Docs/Tutorial.md` — how to use the app (build/measure a Bell state, GHZ state, etc.).
- `Docs/Help.md` — implementation reference, extension guide, troubleshooting.
- `Docs/Todo.md` — status and roadmap.
- `Docs/SwiftQiskit as an external SPM.md` — record of replacing the local `../SwiftQiskit` path
  dependency with a version-tagged remote one (executed), so this app and `SwiftQiskitWalkDemo`
  can be open in Xcode at the same time; also documents the `SwiftQiskitCore` → `SwiftQiskit`
  rename and the removal of the package's duplicate `SwiftQiskitGUI` target, both done as part
  of the same change.
- `Templates/README.md` — an Xcode project template ("Quantum Algorithm App") with a worked
  quantum-walk example for starting a new algorithm-demo app (the `SwiftQiskit` package
  dependency itself is a manual post-generation step, per that template's own README.md);
  see `Docs/TemplatesPlan.md` for the design.
- `../SwiftQiskit/CLAUDE.md`, `../SwiftQiskit/README.md` — the simulator itself: gate tables,
  Dirac notation. The playground pages live in `../SwiftQiskitPlaygrounds`. Consult these for anything about *what the gates compute*
  rather than *how the app is built*.
