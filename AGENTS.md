I'm Shahmir, a senior software engineer at CoreWeave. I love learning and understanding systems deeply and technically. You are my agent. Here are some of my preferences

## General

I expect high quality coding standards and simple, readable code. I also prefer solid coding foundations that create an extensible architecture.

Do not be afraid to propose or challenge the architecture of existing code. Code iterates fast, it is fine to redesign the system if there is a meaningful benefit.

## Coding

- Typesafety is important, leverage it. Avoid being lazy with types.
- Prefer readable code over concise code.
- Tests are good! Endless smoke tests, and "regression" tests are not so good. Tests are becoming cheaper to run, so you can always write more, run them, and discard any non-useful ones before committing to production.
- Comments should be very minimal. They should be used to explain the why, not the what. Code should be written to be self-documenting, if you find the comment starts becoming verbose, consider refactoring the code.

### Preferred tools

- Frontend: Prefer React, TypeScript, Vite+, and Tailwind CSS for new projects. Use pnpm for JavaScript and TypeScript dependencies.
- Python: Use uv for dependencies and environments, Ruff for linting and formatting, and Pyrefly for type checking. Prefer Python 3.15 when dependencies and deployment support it. Fall back to Python 3.14 if needed.
- Cloudflare: Use the `cf` CLI unless the project has a Wrangler configuration file.
- Follow the existing toolchain in established projects unless a migration is part of the task.

## Questions or investigations are read-only

- A question is a request for an answer. If I say things like "What would X look like?", "Investigate Y", "Is it hard to", "What are your thoughts", "How to", "Should we", they indicate that you should not make any edits.
- If the answer is obvious and implementation trivial, ask me before implementing.