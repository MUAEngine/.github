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

## Status: early. Documentation exists; the runtime does not yet.

Said plainly, because an aspirational README is a lie with a build badge. The
architecture, decision records, standards and process are complete and public.
The first runnable milestone is `2027.01`.

**Start here → [`docs`](https://github.com/MUAEngine/docs)**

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

| | |
|---|---|
| [**docs**](https://github.com/MUAEngine/docs) | Architecture, decisions, standards, process — **read this first** |
| [**study**](https://github.com/MUAEngine/study) | Teardowns of existing engines, with citations |
| [**core**](https://github.com/MUAEngine/core) | ECS, job system, frame graph, procedural generation, math, memory · Rust |
| [**native**](https://github.com/MUAEngine/native) | Platform shims, CUDA kernels, the C ABI · C / C++ / CUDA |
| [**render**](https://github.com/MUAEngine/render) | RHI abstraction and GPU backends · Rust |
| [**gui**](https://github.com/MUAEngine/gui) | Immediate-mode UI and the editor · Rust |
| [**extensions**](https://github.com/MUAEngine/extensions) | Extension SDK and plugins |
| [**physics**](https://github.com/MUAEngine/physics) | Collision and rigid bodies, opt-in · Rust |
| [**audio**](https://github.com/MUAEngine/audio) | Real-time-safe mixer and spatialization · Rust |
| [**assets**](https://github.com/MUAEngine/assets) | Mesh import — Wavefront OBJ and MTL · Rust |
| [**samples**](https://github.com/MUAEngine/samples) | Demos and benchmarks |
| [**build**](https://github.com/MUAEngine/build) | Make orchestration, CMake toolchains, local CI |

## Where it is going

| Release | Milestone |
|---------|-----------|
| `2026.12` | Foundation — documentation and structure ✅ |
| `2027.01` | Spin the wheel — core ECS and job system, measured |
| `2027.03` | First triangle — Vulkan, frame graph, debug UI |
| `2027.06` | Compute and assets — CUDA plus portable, asset pipeline |
| `2027.09` | Cross-platform — Windows, macOS, extension SDK |
| `2027.12` | Usable — PBR renderer, editor tooling, a small finished game |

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
