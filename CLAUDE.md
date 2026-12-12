# ops-pov

Proof-of-value engagement for Prairie Freight Co. This is the client's repo and
may hold client data: keep every change scoped to the current spec, and don't
add speculative features.

## Stack

React (Vite + TypeScript) front end, Python FastAPI back end (uv), Supabase
(Postgres, auth, RLS, CLI migrations). Conventions and commands:

@docs/standards/stack.md

## AI-Native SDLC

Each piece of work has one numbered folder under `docs/sdlc/`, named
`NNN-short-name` (e.g. `docs/sdlc/001-status-email-drafts/`). Each stage commits
an artifact to that folder, and the next stage reads it:

1. `intent.md` - problem, users, outcomes, success criteria
2. `spec.md` - behaviour and acceptance criteria, in numbered sections
3. `plan.md` - implementation steps mapped to spec sections

`docs/sdlc/review-policy.md` is shared: it sets what every PR must satisfy
before merge.

Rules:
- Read the prior stage's artifact before starting a stage. Read `spec.md` and
  `plan.md` before writing code.
- Implement only what traces to a `spec.md` section. If a request isn't
  covered, update the spec first, on a `spec/` branch.
- If an artifact is missing, stale, or contradicts the request, stop and ask.
- Commit artifact changes separately from code changes.

## Git workflow

- `origin` is our fork; `upstream` is the client repo. PRs go from `origin`
  branches to `upstream/main`.
- Never push to `upstream`. Its push URL is disabled on purpose; never
  re-enable it.
- One branch per artifact or feature: `spec/`, `feat/`, `fix/`, `chore/`
  (e.g. `feat/shipment-tracking`).
- Small conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, `test:`,
  `refactor:`.
- Implementation PRs cite the spec section they implement; artifact PRs cite the
  artifact they build on (e.g., spec.md cites intent.md).

## Conventions

- No emojis in code, logs, or print output.
- Keep README.md concise.
- Never commit secrets. Add new variables to `.env.example` with placeholders.
- Personal or machine-specific instructions go in `CLAUDE.local.md`, which is
  gitignored.
