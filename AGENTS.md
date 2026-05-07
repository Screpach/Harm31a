You are working on a professional scientific music-composition web app.

Project name:
composer-helper-31

Core identity:
A one-screen composer helper app for 31-EDO / quarter-comma meantone SATB harmonisation.

Non-negotiable theoretical requirements:
- The app must be native 31-EDO.
- The app must not treat 12-EDO, MIDI semitones, Riemannian theory, or Neo-Riemannian theory as the internal harmonic truth model.
- 31-EDO is the native pitch grid.
- Quarter-comma meantone / 31-EDO spelling logic must distinguish enharmonic spellings.
- G# and Ab are not the same object unless an explicitly defined spelling relation says so.
- Native pitch model must use spelled 31-EDO pitches, not 12-tone pitch classes.
- Frequencies must be calculated by 31 equal divisions of the octave:
  frequency = referenceHz * 2 ** ((absoluteStep31 - referenceStep31) / 31)

Core natural pitch classes in 31-EDO:
C = 0
D = 5
E = 10
F = 13
G = 18
A = 23
B = 28

Accidental logic:
half-flat  = -1 step
flat       = -2 steps
natural    =  0 steps
half-sharp = +1 step
sharp      = +2 steps
double-flat = -4 steps
double-sharp = +4 steps

Primary build order:
1. Architecture and structure.
2. 31-EDO piano keyboard + sound engine.
3. Score editor for S-A-T-B.
4. Rule checker and harmoniser.
5. Full audit, tests, fixes, and verification.

Technology target:
- Vite
- React
- TypeScript
- Native Web Audio API for sound
- SVG/React UI
- VexFlow may be used for notation support, but must not own the pitch model
- Tone.js may be used only for optional scheduling/effects, not as the pitch authority
- Zustand or equivalent lightweight state management is acceptable
- Vitest for tests

Quality standard:
- Production-quality TypeScript
- Strong domain separation
- No hidden 12-EDO assumptions
- Clean architecture
- Testable algorithms
- Clear comments only where useful
- No oversized files
- No placeholder business logic in completed modules
- Every phase must leave the app runnable

When you finish:
- Summarize changed files.
- Explain how to run the app.
- Explain how to run tests.
- List remaining limitations honestly.
