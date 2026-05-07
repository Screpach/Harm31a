# Development Workflow

## Prompt Execution Sequence
1. Run Prompt 0 first (repository preflight).
2. Run Prompt 1 (architecture and structure).
3. Add the keyboard mockup image at `public/mockups/piano-layout.png` before Prompt 2.
4. Run Prompt 2 (piano and audio).
5. Run Prompt 3 (score editor).
6. Run Prompt 4 (rules and harmoniser).
7. Run Prompt 5 (audit and polish).

## Quality Gates Per Prompt
- Run tests after each prompt.
- Run build after each prompt.
- Commit only after tests and build succeed for that stage.
