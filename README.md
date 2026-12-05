# Forma, in the Browser — a Concept Demo

An interactive web demo of the **idea** behind [Forma](https://github.com/wrong-nebula/forma) — a pure-Rust headless 3D modeling engine built for AI agents. This page is a **concept simulation, not the real Forma engine**.

**Source of the idea:** a Threads post by [@aibrary_ai](https://www.threads.com/@aibrary_ai/post/DgjPq4xiG1T) (Dec 4, 2026) about Forma, and the project's own README (read Dec 5, 2026).

## What this demo shows

1. **The idea in 30 seconds** — why AI 3D modeling through Blender breaks (about 1 in 5), and what Forma changes: a ~1.7 MB engine, a small pipe language (`box | bevel | cut`), and automatic overlap / wall-thickness checks.
2. **An interactive 3D assembler** — three presets (Flange, Bracket, Playground) plus a small pipe editor. Models are built with **real boolean subtraction in the browser** (three-bvh-csg), so the holes are actual holes, not textures. Drag to orbit, scroll to zoom.
3. **A live lint panel** — recomputed from the model parameters on every rebuild: minimum wall thickness (threshold 0.20), hole-to-edge distance, and a per-pair contact graph (INTERSECTING / CONTACT / NEAR_GAP / DISJOINT). Push a hole to the edge or into another hole in the Playground and watch it fail.
4. **What the demo is — and isn't** — an honest boundary, with a link to the real project.

## How to run it

Open `index.html` in a browser (double-click, or serve the folder with any static server). No build step, no backend, no keys. Once GitHub Pages is enabled on the repo, it is also live at `https://jeonck.github.io/forma-example/`.

The page is English by default with a Korean toggle (top right). Korean text uses Gowun Batang.

## What is simulated vs real

| | Real Forma (the project) | This demo |
|---|---|---|
| 3D kernel | Pure-Rust polyhedral B-rep kernel | three-bvh-csg (JS) in the browser |
| Pipe language | Full Forma-Pipe (`box \| bevel \| shell \| cut`, semantic selectors, `mat`, `section`, …) | A small subset: `box`, `bevel`, `cut(cyl(...))`, `at=[...]`; `mat`/`section` accepted and ignored |
| Lint | `forma lint` / `inspect` — geometric facts, contact graph, wall thickness | Analytic checks from the model parameters (same idea, simpler math) |
| Output | `.glb` / `.stl` / `.step` / `.3mf` / renders / blueprints | On-screen model only, no export |
| Running | CLI, MCP server, WASM (npm `forma-3d`) | Static page, no server |

## Verified vs not verified

**Verified in this repo (Dec 5, 2026):**

- The comparison numbers come from the Forma README's own table (read Dec 5, 2026): cold-start eval + GLB export 1,306.8 ms vs 15.3 ms; completion tokens 294,661 vs 84,551 (3.49× fewer); pass rate 79.1% vs 95.5–100%; binary 953 MB vs ~1.7–1.8 MB native (~0.8–0.99 MB WASM); peak memory 223 MB vs ~6–14 MB; 4 MCP tools (eval, inspect, tx, export), 900 o200k-token schema budget.
- Repo facts: created Dec 2, 2026; 8,861 stars, 719 forks, GPL-3.0 (read Dec 5, 2026).
- The demo itself was verified in a headless browser: page loads with 0 console errors; each preset builds a model (real holes confirmed by raycast in a probe); moving a slider updates the lint panel; the KO toggle translates the body copy; the pipe editor accepts the README flange script and rejects a bad script with a readable error.

**Not independently verified:**

- The benchmark numbers above are the project's own README claims. They were not re-measured here.
- The Threads post's framing ("fails 1 in 5", "7.9K stars in 3 days") is the author's summary, not an independent measurement.

## Files

- `index.html` — the whole demo in one self-contained file (Three.js + three-bvh-csg via pinned CDN import map).
- `README.md` — this file.

## Korean — 빠른 시작

이 페이지는 **Forma 아이디어의 개념 시뮬레이션**입니다. 실제 Forma 엔진이 아닙니다.

- `index.html`을 브라우저로 열면 됩니다. 빌드도, 서버도, 키도 필요 없습니다.
- 오른쪽 위 버튼으로 한국어 전환이 됩니다 (한국어 텍스트는 고운바탕).
- **플랜지 / 브래킷 / 놀이터** 프리셋을 눌러보세요. 구멍은 텍스처가 아니라 실제 불리언 차감으로 뚫린 진짜 구멍입니다.
- 놀이터 슬라이더로 구멍을 모서리까지 밀거나 다른 구멍 쪽으로 밀어보세요. 검사 패널이 실패를 잡아냅니다.
- 파이프 편집기에 README의 플랜지 스크립트를 그대로 붙여넣고 실행해보세요. 잘못된 스크립트는 읽기 쉬운 오류 메시지를 보여줍니다.
- 비교 숫자는 프로젝트 README의 자체 주장이며, 독립 검증된 것이 아닙니다.
