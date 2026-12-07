---
name: product-prototype-video
description: Use whenever the user requests a UI prototype or mock demonstrated in an MP4 video, including existing product redesigns, interaction concepts, and animation previews.
---

# Product prototype video

## Establish the contract

State the requested outcome and the work needed before implementing: the product and exact surfaces, existing visual and interaction rules, requested changes, real or authorized synthetic data, devices/viewports, interactions, and the MP4 deliverables. Carry forward prior approvals, design decisions, and explicit prohibitions. Resolve material uncertainty without inventing product behavior.

## Build the actual candidate

- For an existing product, inspect its real components, styles, themes, assets, runtime, and applicable requirements. Implement the prototype in the product code first, preserving existing behavior outside scope. Do not substitute standalone HTML, generated imagery, or a staged imitation for the product unless the user explicitly asks for one.
- Run an isolated candidate using the product's supported runtime and the requested or permitted data. Keep credentials and private data out of logs and shared evidence. Establish the exact source revision and generated bundle or artifact actually loaded; fail closed if the app is serving a stale or different build.
- A mock requested as a concept for a brand-new product may be a standalone prototype. Identify it as such and do not present it as a real product build.

## Record and inspect

- Record continuous MP4 footage from the actual candidate UI at each requested viewport. Show all requested before/after, hover, click or touch states, both sides of the interaction, animations, and relevant menus. Use a visible pointer or touch indicator when it helps. Preserve the product's real appearance and context; do not silently replace content or hide relevant UI.
- Examine the recorded footage and its frames yourself. Check positioning, clipping, spacing, padding, shape, color, typography, interaction transitions, and whether neighboring content shifts or is obscured. Fix discrepancies in the actual product, rebuild, and rerecord the final candidate.
- Respect any explicit restriction on end-to-end testing or review. Recording a requested visual demonstration is not a claim that E2E tests ran. Follow the user's required E2E surface and delegation rules if E2E testing is separately authorized.

## Deliver

Link each MP4 and identify the build or source revision it records, the viewport, data provenance, and any material limitations. Explain what changed and report actual checks and outstanding work. Never claim that a conceptual mock or a video of another build proves the candidate works.
