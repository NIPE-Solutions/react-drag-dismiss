# Changelog

## 1.0.2 — 2026-12-07

- Support Node.js 26 alongside Node.js 24 and run the quality checks on both versions.

## 1.0.1 — 2026-11-25

- Expand the README with use cases and complete integration examples.
- Fix overflow on narrow documentation pages and add project support links to the homepage.
- Update development and release tooling, including Vite 8.3.8 and the compatible React plugin.

## 1.0.0 — 2026-09-30

- Stabilize the existing `DragDismiss` component, public TypeScript types, logical direction model, callback lifecycle, and `core.css` styling contract.
- Expand lifecycle and interaction coverage for cancellation, lost pointer capture, callback snapshots, reduced motion, RTL, editable descendants, click suppression, vertical gestures, and browser errors.
- Verify the exact ten-file package in isolated React 18 and React 19 consumers across ESM, CommonJS, strict TypeScript, CSS exports, and server rendering.
- Publish the reviewed tarball through a protected two-stage npm workflow with provenance and an exact SHA-512 artifact handoff.

## 0.1.0-alpha.1 — 2026-09-06

- Preserve continuous offset and progress across React renders and preserve consumer transforms with independent CSS translation.
- Add velocity-aware bounded settling, deterministic gesture-start snapshots, and interruptible snap-back continuity.
- Add optional `onDismissComplete` after mounted departure while keeping `onDismiss` as immediate semantic commitment.
- Scope global blur handling to active pointer sessions and keep 1,000 idle instances free of global listeners, animation frames, and observers.
- Reject empty or mixed-axis directions and invalid thresholds with precise errors.
- Protect text-editing controls for mouse, touch, and pen, and add `data-drag-dismiss-ignore` for custom interaction surfaces.
- Expand lifecycle, integration, troubleshooting, performance, and real-device documentation.

## 0.1.0-alpha.0

- Initial drag-to-dismiss primitive with logical directions, intent arbitration, recent velocity, resistance, interruptible settling, reduced motion, SSR-safe packaging, and documentation.
