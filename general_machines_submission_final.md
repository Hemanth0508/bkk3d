# BKK-3D: Bangkok Urban Feasibility & 3D Massing Engine

**Submission for Founding Team Engineer, Generalist · General Machines / Silicon Bricks**

## 1. Live Link

* **Live Application URL:** https://bkk3d.vercel.app/

* **Access Verification:** Verified viewable in an Incognito/signed-out browser window with zero authentication required (loads `site.json` automatically with multi-endpoint Overpass API fallback).

## 2. Repo

* **GitHub:** https://github.com/Hemanth0508/bkk3d/.

* **Included Artifacts:**

  * `General Machine.html` (complete zero-build single-file application: Three.js WebGL scene, synchronized 2D HTML5 Canvas CAD map, 1 m cellular zoning engine, interactive rule controls, plain-English Rule Book, and 20-test verification suite)

  * `site.json` (real OpenStreetMap snapshot of buildings, roads, and parks within 300 m of BTS Phrom Phong at `13.7306°N, 100.5698°E`, including height provenance flags)

## 3. One-Pager

### 1. What you understood

A real estate developer in Bangkok needs an instant, honest answer before hiring an architect: *given an arbitrary parcel boundary, its fronting road(s), and a target building type, how large and how tall can we legally build, and what viable massing options fit?* In Bangkok, these limits come from the **2013 Bangkok Comprehensive Plan (B.E. 2556)** (currently still in force while the 4th Revision undergoes public notice ahead of an expected mid-2027 enactment) and **Ministerial Regulations No. 33 (B.E. 2535) & No. 55 (B.E. 2543)** (low-rise vs. `> 23 m` high-rise setback bands, the `≥ 10 m` road width requirement for buildings `> 23 m`, and the **2:1 road-width sky plane**). Because real parcels can be irregular, trapezoidal, L-shaped, or corner lots, and because open data has gaps, the tool had to evaluate arbitrary polygons live on a real Bangkok map, explicitly separate **VERIFIED** statutory facts from editable **ASSUMPTIONS**, and explain failures with actionable fixes.

### 2. What you did, and why

* **Real Bangkok Site (`BTS Phrom Phong · 13.7306°N, 100.5698°E`, 300 m radius):** Loads real OpenStreetMap buildings, roads, and parks from `site.json` (or live via 4 Overpass API mirrors, or drag-and-drop GeoJSON/OSM upload). Buildings lacking OSM `height` or `building:levels` tags are extruded at a 15 m default and explicitly counted as `"estimated"` in the header, while the active editable lot is clearly flagged as an **Illustrative Test Plot** until confirmed on BMA CityPlan (`cpd.bangkok.go.th`).

* **Synchronized 2D Map + 3D Orbit Studio:** Built a split-pane **2D CAD Plan + 3D Three.js Viewport** with draggable dividers, light/dark themes, solar shadow study (`07:00–17:00`), freehand plot drawing (`Draw plot`), corner dragging, edge splitting, vertex deletion, multi-edge corner road frontage selection, and automatic placement away from existing roads and buildings.

* **Three Massing Concepts, 9-Check Compliance & "What Now" Advisor:** Generates **Concept A** (Landmark tower + active podium), **Concept B** (Street slab + active retail frontage), and **Concept C** (Full-envelope stress test), backed by a 9-row pass/fail checklist, area reconciliation, a **What Now** advisor with one-click fixes (`Auto-fit floors`, `Podium coverage 70%`, `Add a basement level`), a searchable plain-English **Rule Book**, and a **20-test deterministic + 150-plot fuzz suite**.

### 3. Technical decisions, and why

* **Architecture (`Zero-Build Single-File HTML + Three.js r128 + HTML5 2D Canvas`):** Kept the entire geometry, zoning, UI, and 3D rendering pipeline in a single self-contained file (`index.html`) paired with `site.json`. Every slider drag, corner move, or rule toggle updates the 2D plan, 3D meshes, checklist, and volume-delta audit log instantaneously with zero backend latency.

* **How Allowed Space is Worked Out (`1 m Cellular Feasibility Field`):**

  * Discretizes the parcel into a **1 m × 1 m grid** (`field()`), testing every cell center for polygon inclusion (`inP`), minimum Euclidean distance (`dSeg`) to every front and side/rear edge across both height bands (`≤ 23 m` and `> 23 m`), the `≥ 10 m` road rule, the `H ≤ k × (road + d)` sky plane, and the flat height cap.

  * *Why cellular discretization:* It handles convex, concave L-shaped, multi-frontage corner plots, and disconnected pockets uniformly with zero self-intersection artifacts, and validates grid area against exact Shoelace area within a `3%` tolerance check (`Check #8`).

  * *Massing Guarantee:* Concepts A, B, and C are assembled strictly from valid allowed cells (`design()`), ensuring proposed designs never spill outside setbacks or the 3D envelope unless the user explicitly forces an override (such as forcing 70 floors).

* **Where Site Data Comes From (`site.json` + Multi-Mirror Overpass):** Ships with pre-fetched local-metric OSM data in `site.json` (converted from WGS84 around `13.7306°N, 100.5698°E`) so the scene renders immediately offline, while supporting live Overpass fetches across 4 mirrors (`overpass-api.de`, `kumi.systems`, `private.coffee`, `maps.mail.ru`), coordinate jumping anywhere in Bangkok (`13.4–14.1°N, 100.2–100.95°E`), and `site.json` export/import.

* **How It Was Kept Smooth:** Context buildings, parks, and roads are merged into single static draw calls via `THREE.BufferGeometryUtils.mergeBufferGeometries`, while the 3D envelope and concept bands generate exterior-only heightmap faces (`hm` / `hmB`) and dispose previous geometries cleanly on every update.

### 4. What's still wrong, and what you'd do next

* **What's still wrong / simplified:**

  1. *1 m Voxel Stepping:* Because the envelope and concept meshes are built on a 1 m grid, diagonal edges and sloped roofs appear stepped at 1 m resolution rather than analytical smooth planes.

  2. *GFA Exemptions & Single Zone Default:* GFA is computed as the full footprint sum per floor without modeling Thai Building Control exemptions (elevator cores, mechanical rooms, structured parking floors, or cantilevered balconies), and the default zone (`พ.5`, FAR 10:1) is prefilled as an assumption rather than queried live from BMA GIS.

  3. *OSM Carriageway Width vs. Legal ROW:* Road width is prefilled from OpenStreetMap highway tags/lanes (tarmac width), which is typically narrower than the legal Department of Lands right-of-way (`ROW`).

* **What I'd do next:**

  1. Add an analytical half-plane / marching-squares mesh pass so sloped sky-plane roofs and diagonal setbacks render smoothly while keeping the 1 m grid as an exact invariant verifier.

  2. Connect directly to BMA CityPlan (`cpd.bangkok.go.th`) and Department of Lands cadastral layers so clicking a real Bangkok *Chanote* parcel auto-populates its official zone color, legal ROW, and GFA exemptions.

  3. Model statutory parking ramp/aisle geometry and core/balcony GFA deductions explicitly per floor band.

## 4. Transcripts

### What the AI missed, how I caught it, and how I researched it

1. **Unverified Rules Presented as Hard Facts:** Early iterations treated every Bangkok zoning number (setbacks, OSR, height cap, parking ratio, and bonus FAR) as fixed statutory truth. Reviewing the actual Bangkok Comprehensive Plan B.E. 2556 and MR 33 / MR 55 showed that only Zone `พ.5` (`FAR 10:1`) and the `≥ 10 m` road requirement for buildings `> 23 m` (MR 33 Clause 2) were verified against primary citations, while specific setback tiers, OSR percentages, and the 20% CBD FAR bonus require site-specific confirmation. I redesigned the rule engine to tag every rule `VERIFIED` or `ASSUMPTION`, made every assumption editable, and added the **Provisional result** banner whenever assumptions or overrides are active.

2. **Concave L-Plot & Corner Frontage Edge Cases:** Initial polygon offsetting clipped only convex boundaries and assumed a single south-facing road edge, which corrupted concave L-plots and prevented corner-lot testing. Switching to a 1 m cellular distance field (`dSeg` across `S.fr` road edges) with a 20-test suite, including a 150-plot randomized fuzz test (`Test #14`) and notch-rejection check (`Test #5`), eliminated boundary breaches completely.

3. **Silent Over-Height Overrides & Dead-End Failures:** When users dragged floor counts past legal limits or shrank plots until setbacks collapsed the footprint, early builds either silently clamped values or showed an empty screen. I updated `design()` to honor forced floor counts so violations surface honestly in the checklist (`Test #20`), and built the **What Now** advisor (`advise()`) to diagnose the exact binding rule and offer one-click remedies.

### Raw, Unedited Transcript Links (Earliest Sessions)

The working sessions were not published as public share links, so there are no transcript URLs to include. The implementation, decisions, and issues encountered are documented in the sections above.

## 5. Your Setup

1. **Tools, models, and agents used day to day:** Claude Code for codebase implementation, debugging, and iteration; ChatGPT for architecture discussion, problem decomposition, and review; browser-based research and local scripts for inspecting data and validating behavior. In the GrabOn Swarm Runtime project, I also integrated Gemini Flash as the orchestrator and Groq-hosted Llama 3, Mistral, and Gemma models for specialized data, reporting, and compliance tasks. Those runtime models are project integrations, not a claim that I use every model daily.

2. **How you run them (parallel sessions, rules files, skills, MCP servers, automations):** I break unfamiliar work into domain research, data inspection, implementation, and verification rather than asking an agent to build the whole system in one pass. I keep verified facts separate from assumptions, make uncertain rules editable, and use deterministic tests for important invariants and edge cases. For agent systems, I add explicit tool boundaries, persistent state, authorization checks, budget limits, and audit events. I use MCP integrations where a task needs a structured external tool interface; I do not rely on unverified mock data as evidence.

3. **Roughly how many tokens, or how much money, you spend a month:** I do not currently maintain a reliable monthly token or spend total, so I would rather not invent a number. Usage varies by project and by whether I am using a subscription product or metered API calls.

4. **Most ambitious thing built mostly with AI (link + where the AI broke):** [GrabOn Swarm Runtime](https://github.com/Hemanth0508/GrabOn_Swarm_06). I built a multi-agent runtime with persistent governance state, tool-call interception, identity and authority checks, budget enforcement, PII-taint propagation, idempotency, fail-closed behavior, and hash-chain audit events. Where the AI broke: agents could lose constraints across handoffs, mis-handle tool failures, or make decisions without sufficient authority. I addressed those failure modes with an authoritative state layer, explicit policy decisions, human approval gates, and deterministic tests.

5. **How you get up to speed on a codebase or domain you've never seen:** First map the system boundaries and identify the critical user outcome. Then inspect the existing code, data contracts, and real inputs before changing anything. I separate confirmed domain rules from assumptions, build a small end-to-end path, and add tests around normal cases, boundary conditions, and failure paths. I keep uncertain decisions configurable until they can be verified.

6. **Experience with 3D, vision, diffusion, local or open-source models:** `[e.g., Three.js / WebGL procedural geometry and 2D/3D CAD projections, geospatial GeoJSON/OSM pipelines, and running local open-weight LLMs and vision/diffusion workflows via Ollama / ComfyUI / PyTorch, customize with your specific projects.]`

## 6. Your Best Project

* **Project Link:** https://github.com/Hemanth0508/GrabOn_Swarm_06

* **What was mine:** I designed and implemented the runtime architecture and its enforcement path: persistent SQLite-backed governance state, typed agent/tool interactions, identity and authority checks, budget controls, PII-taint propagation, idempotency, fail-closed handling, and auditable events. I also built the verification scenarios and concurrency safeguards.

## 7. About You

* **Who you are:** I’m Hemanth Porapu, a 2025 Computer Science graduate (B.Tech CSE, JNTU-Gurajada Vizianagaram) and independent AI engineer based in Visakhapatnam. I build applied AI systems, agent runtimes, integrations, and reliability tooling, with hands-on work across Python/FastAPI, Node.js, databases, and React. My recent projects focus on making AI agents safer and more dependable when they interact with real tools and operational data.

* **Résumé:** `https://drive.google.com/drive/folders/1dn0iIx47CpvNfkTHWagrXvLDSySxGxHm?usp=sharing`

* **LinkedIn:** https://www.linkedin.com/in/hemanthporapu1511/

* **GitHub:** https://github.com/Hemanth0508

* **Portfolio / Personal Site:** No separate portfolio site.

* **Other Projects:**
  * [Freshdesk MCP Connector (deployed)](https://freshdesk-mcp-connector-chi.vercel.app/): MCP tools for listing, retrieving, and searching Freshdesk tickets and contacts, with automated and live-style tests.
  * [Composio AI Production Ops (repository)](https://github.com/Hemanth0508/composio_ai_production_ops) · [deployed case study](https://composio-ai-production-ops.vercel.app/): evidence and validation workflow over 100 app records, 272 evidence items, and 21 human-review flags.
  * [Agent Governance](https://github.com/Hemanth0508/agent_governance): FastAPI-based demonstrations of constraint persistence, governance decisions, and audit behavior.
  * [LLM Sentinel](https://github.com/Hemanth0508/LLM_Sentinel): Go CLI for inspecting LLM API usage logs and identifying policy violations.
  * [Bionic Flow Radiology Report Validator (deployed)](https://bionic-flow-radiology-report-valida-ashen.vercel.app/): validation workflow for laterality, negation, measurements, source attribution, and sign-off state.