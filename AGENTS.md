# Harm31a Codex Instructions

## Project Identity
- **Official app name:** Harm31a
- **Repository name:** Harm31a
- **Package name:** harm31a
- **Product description:** One-screen professional composer helper app for **31-EDO / quarter-comma meantone SATB harmonisation**, voice-leading checks, counterpoint checks, and later SATB generation.

## Non-Negotiable 31-EDO Theory Rules
- The app must be native **31-EDO**.
- The app must not treat **12-EDO**, MIDI semitones, **Riemannian theory**, or **Neo-Riemannian theory** as the internal harmonic truth model.
- **31-EDO is the native pitch grid.**
- Quarter-comma meantone / 31-EDO spelling logic must distinguish enharmonic spellings.
- `G#` and `Ab` are not the same object unless an explicitly defined spelling relation says so.
- Native pitch model must use **spelled 31-EDO pitches**, not 12-tone pitch classes.
- Frequency calculations must use:
  - `frequency = referenceHz * 2 ** ((absoluteStep31 - referenceStep31) / 31)`
- No hidden 12-EDO assumptions may be introduced.

## Native Pitch Constants (31-EDO)
- `C = 0`
- `D = 5`
- `E = 10`
- `F = 13`
- `G = 18`
- `A = 23`
- `B = 28`

## Accidental Logic (31-EDO)
- `half-flat = -1 step`
- `flat = -2 steps`
- `natural = 0 steps`
- `half-sharp = +1 step`
- `sharp = +2 steps`
- `double-flat = -4 steps`
- `double-sharp = +4 steps`

## Technology Target
- Vite
- React
- TypeScript
- Native Web Audio API
- SVG/React UI
- Zustand or equivalent lightweight state management
- Vitest
- ESLint
- Prettier
- VexFlow may be used later for notation support, but must not own the pitch model.
- Tone.js may be used later only for optional scheduling/effects, not as pitch authority.

## Build Order
1. Repository preflight and identity correction.
2. Architecture and structure.
3. 31-EDO piano keyboard + sound engine.
4. SATB score editor.
5. Rule checker and harmoniser.
6. Full audit, tests, fixes, and verification.

## Code Quality Rules
- Production-quality TypeScript.
- Strong domain separation.
- Clean architecture.
- Testable algorithms.
- Clear comments only where useful.
- No oversized files.
- No placeholder business logic in completed modules.
- No hidden 12-EDO assumptions.
- Every phase must leave the app runnable.

## Testing Requirements
- Use Vitest for unit and integration tests.
- Run tests and build checks after each completed prompt/stage.
- Treat failing checks as blockers for progressing to the next stage.

## Completion Reporting Requirements
When finishing a task, Codex must provide:
- Summary of changed files.
- Commands run.
- Tests run and results.
- Build result.
- Remaining limitations and follow-up risks.
