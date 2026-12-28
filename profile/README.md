<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# MUA Engine

**A cross-platform game engine in Rust, C++, C, CUDA and Make.**
High-performance, and designed to be pleasant to work with.

By [Maifee Ul Asad](https://github.com/maifeeulasad) · MIT licensed ·
version `2026.12.0`

---

## Status: it runs. Early, but it runs.

A fortnight in: **1,114 tests passing**, eight samples that draw on screen, a
scene editor with a 3D viewport, four graphics backends, rigid-body physics and
an audio mixer. The architecture, decision records and standards came first and
are still the thing to read first — but the runtime is no longer a promise.

What it is not: a product. There is no Windows or macOS build yet, no PBR
renderer, no shipped game. The next milestone is `2027.01`.

**Start here → [`docs`](https://github.com/MUAEngine/docs)** ·
run something → [`samples`](https://github.com/MUAEngine/samples)

```bash
git clone https://github.com/MUAEngine/samples && cd samples
make run-gltf-viewer            # a glTF model, textured, on screen
make run-window                 # procedural terrain, live, on the GPU
make ci                         # the whole gate, offline
```

---

## What makes it different

The world does not need another Unity. It does have gaps a small, disciplined
project can fill, and those are what this aims at.

- **Builds that just work.** Clean checkout plus `make` gives you a running
  engine. No account, no launcher, no cloud credits.
- **Embeddable, not a framework.** A stable C ABI means any language can drive
  it, inside its own event loop. Your game embeds the engine; the engine does
  not own your `main()`.
- **GPU compute as a first-class subsystem.** Designed against a compute
  abstraction from day one, with CUDA as the reference backend — and never a
  feature that works on only one vendor's hardware.
- **Every decision written down.** Nothing structural changes without a record
  of why.

## Repositories

Eighteen, because a change to one subsystem should not rebuild another and a
reader should be able to hold one repository in their head. The binding
decisions live in `docs` as ADRs, not in code.

| | |
|---|---|
| [**docs**](https://github.com/MUAEngine/docs) | Architecture, decisions, standards, process — **read this first** |
| [**study**](https://github.com/MUAEngine/study) | Teardowns of existing engines, with citations |
| [**core**](https://github.com/MUAEngine/core) | ECS, scheduler, math, memory, platform, VFS, profiler · Rust |
| [**native**](https://github.com/MUAEngine/native) | Platform shims, CUDA kernels, the C ABI · C / C++ / CUDA |
| [**render**](https://github.com/MUAEngine/render) | RHI, GL and Vulkan backends, a software rasterizer, sprites · Rust |
| [**assets**](https://github.com/MUAEngine/assets) | OBJ and glTF import, textures, the runtime form |
| [**scene**](https://github.com/MUAEngine/scene) | The transform hierarchy, its file format, and the pass that flattens it |
| [**physics**](https://github.com/MUAEngine/physics) | Collision detection and rigid-body dynamics, linear and angular |
| [**audio**](https://github.com/MUAEngine/audio) | Mixing, spatialization and the output device |
| [**gui**](https://github.com/MUAEngine/gui) | The immediate-mode UI toolkit — no graphics API linked |
| [**app**](https://github.com/MUAEngine/app) | Window, input, timing, rendering and audio in one loop |
| [**editor**](https://github.com/MUAEngine/editor) | The scene editor: outliner, inspector, 3D viewport, undo |
| [**extensions**](https://github.com/MUAEngine/extensions) | Extension SDK and plugins |
| [**samples**](https://github.com/MUAEngine/samples) | Demos and benchmarks — the things you can run |
| [**build**](https://github.com/MUAEngine/build) | Make orchestration, CMake toolchains, local CI |

## What runs today

| | |
|---|---|
| Samples | `spin`, `triangle`, `terrain`, `window`, `obj_viewer`, `gltf_viewer`, `sprites`, `articulated` |
| Graphics backends | `null`, `cpu`, `gl` on screen · `vulkan` renders offscreen, no swapchain yet · `metal` and `d3d12` are stubs that say so |
| Assets | OBJ, glTF and GLB with textures and animations, WAV audio, all through a sandboxed VFS |
| Physics | Rigid bodies, linear and angular, with friction and a fixed step |
| Effects | A material system with per-material batching, and particle emitters |
| Audio | A mixer with spatialization, on a real device, fed from WAV files |
| Editor | Outliner, inspector, perspective viewport, undo, model loading, click-to-pick, a translate gizmo |
| Tests | **1,114 passing, 0 failing, 0 ignored**, across twelve code repositories |

The CPU rasterizer is not a fallback — it is the **oracle**. GL and Vulkan are
checked against it pixel by pixel, which is how a backend bug gets found by a
test rather than by someone's eyes. It matters most on Vulkan: this machine has
no validation layer, so API misuse is silent and the oracle is the only check
there is.

## Where it is going

| Release | Milestone | State |
|---------|-----------|-------|
| `2026.12` | Foundation — documentation and structure | ✅ shipped |
| `2027.01` | Spin the wheel — core ECS and job system, measured | mostly done; command buffers and the work-stealing scheduler still open |
| `2027.03` | First triangle — Vulkan, frame graph, debug UI | arrived early; Vulkan has **no swapchain**, the frame graph is not written |
| `2027.06` | Compute and assets — CUDA plus portable, asset pipeline | compute done and parity-checked; OBJ, glTF and textures import, no offline cooker |
| `2027.09` | Cross-platform — Windows, macOS, extension SDK | SDK done; Metal and D3D12 are stubs, blocked on hardware |
| `2027.12` | Usable — PBR renderer, editor tooling, a small finished game | editor started; no PBR, no game |

Most of `2027.03` and half of `2027.06` arrived early, while two items from
`2027.01` are still open, and physics and audio were never scheduled at all.
The plan was wrong in both directions at once, which is the normal case and the
reason the [roadmap](https://github.com/MUAEngine/docs/blob/main/analysis/08-roadmap.md)
records dates rather than hiding them.

Releases are [date-based](https://github.com/MUAEngine/docs/blob/main/process/versioning.md)
and ship on the calendar. Scope moves; the date does not.

## Things worth knowing before you contribute

- **No GitHub Actions.** Verification is `make ci`, runnable by anyone,
  offline. [Why](https://github.com/MUAEngine/docs/blob/main/adr/0005-no-github-actions-local-ci.md).
- **Mini commits, pushed immediately.** One logical change per commit.
- **Data-oriented hot paths, object-oriented seams.** The test is whether a
  thing is dispatched once per *entity* or once per *subsystem*.
  [Why](https://github.com/MUAEngine/docs/blob/main/adr/0006-ecs-core-with-oop-seams.md).
- **A performance claim without a benchmark citation gets removed in review.**

[Contributing](https://github.com/MUAEngine/docs/blob/main/CONTRIBUTING.md) ·
[Security](https://github.com/MUAEngine/docs/blob/main/process/security.md)
