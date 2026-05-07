# Harm31a

Harm31a is a one-screen professional composer helper app for **31-EDO / quarter-comma meantone SATB harmonisation**, voice-leading checking, counterpoint checking, and later SATB generation.

## Theoretical Basis
- Native 31-EDO pitch grid.
- Enharmonic spellings are distinct musical objects unless explicitly mapped.
- Internal pitch authority is spelled 31-EDO, not 12-EDO pitch classes.
- Frequency model:
  - `frequency = referenceHz * 2 ** ((absoluteStep31 - referenceStep31) / 31)`

## Current Status
**Pre-implementation / initialized repository** (Prompt 0 complete target).

## Build Roadmap
0. Repository preflight.
1. Architecture and structure.
2. 31-EDO piano keyboard + sound engine.
3. SATB score editor.
4. Rule checker and harmoniser.
5. Audit, tests, and polish.

## Planned Technology Stack
- Vite
- React
- TypeScript
- Native Web Audio API
- SVG/React UI
- Zustand (or equivalent lightweight state management)
- Vitest
- ESLint
- Prettier

## Installation (Placeholder)
Installation steps will be added in Prompt 1 when project scaffolding is created.

## Development (Placeholder)
Development workflow commands will be added in Prompt 1.

## Testing (Placeholder)
Testing instructions will be added in Prompt 1.

## Important Warning
12-EDO, MIDI semitone indexing, and Neo-Riemannian/Riemannian systems must **not** be used as the internal pitch authority.

## Piano Mockup Asset
Place the piano mockup image at:

`public/mockups/piano-layout.png`
