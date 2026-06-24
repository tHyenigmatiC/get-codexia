# Codexia

**Remember why your code looks the way it does.**

[Codexia](https://get-codexia.vercel.app/) turns merged GitHub pull requests into **project memory** — structured engineering decisions with rationale, evidence, and relationships — then surfaces that memory when new PRs open.

```txt
Pull Requests → Engineering Decisions → Relationships → Project Memory → PR Decision Check
```

---

## The problem

Teams make important decisions in pull requests every week. Then people rotate, context fades, and the next reviewer asks: *"Didn't we already decide this?"*

Codexia extracts those decisions, connects them over time, and reminds reviewers when a new change touches past choices.

When a PR opens, Codexia surfaces related past decisions, severity, and review actions:

![PR Decision Check](docs/screenshots/pr-decision-check.png)

---

## Try it

| | Link |
|---|---|
| **Sign in** | [get-codexia.vercel.app](https://get-codexia.vercel.app/) |
| **Public demo** | [get-codexia.vercel.app/demo](https://get-codexia.vercel.app/demo) — read-only, no GitHub login |

### Early beta access

We're onboarding a small number of teams. Best fit if your repo has **merged PR history** with real engineering discussion.

**Contact:** [kapilmuni209@gmail.com](mailto:kapilmuni209@gmail.com)

---

## What Codexia does

### Project Memory

Codexia ingests **merged pull requests** and extracts engineering decisions:

- Rationale, alternatives, and consequences
- Evidence quotes from PR title, body, comments, and diffs
- Attribution (human discussion, code-derived, AI-inferred, or mixed)
- Authenticity signals so weak guesses don't become trusted history

Browse, search, filter, and export decisions as ADR markdown or JSON.

### Chat with your codebase

Ask natural-language questions grounded in stored decisions:

```txt
Why did we move ingestion out of Vercel?
What decisions affected authentication?
Which decisions conflict with each other?
```

### PR Decision Check *(early beta)*

When a pull request is **opened, updated, or reopened**, Codexia:

1. Finds related past decisions from project memory
2. Checks for conflicts and stale or at-risk decisions
3. Posts **review actions** on the PR with severity (high / medium / low)
4. Adds a GitHub check run summary

Example output on a real PR:

- **Severity:** LOW — aligned with project memory
- **Related:** 5 past decisions (semantic match to the changed area)
- **Conflicts:** 0 · **Stale:** 0
- Preview of the decision that will be stored when the PR merges

Checks run in **observe mode** by default — advisory only, non-blocking.

---

## See it in action

Follow the path from first visit to PR checks on your repos.

### Sign in or explore the demo

![Codexia home](docs/screenshots/home.png)

![Public demo](docs/screenshots/demo.png)

### Connect and sync repositories

Connect GitHub repos and backfill merged PR history into memory.

![Repos sync](docs/screenshots/repos-sync.png)

### Project Memory

Browse extracted engineering decisions from merged PRs.

![Project Memory](docs/screenshots/project-memory.png)

### Decision detail

Rationale, evidence, attribution, and relationships for each decision.

![Decision detail](docs/screenshots/decision-detail.png)

### Chat with your codebase

Ask questions grounded in stored project memory.

![Chat](docs/screenshots/chat.png)

### PR Decision Check on a real pull request

Once memory is built, new PRs get related decisions, severity, and review actions.

![PR Decision Check](docs/screenshots/pr-decision-check.png)

### PR check rollout

Workspace PR check policy and rollout metrics.

![PR checks rollout](docs/screenshots/repos-rollout.png)

---

## How it works

```txt
Connect GitHub repo
  ↓
Sync merged PRs (background worker)
  ↓
Extract decisions → detect relationships → build embeddings
  ↓
Browse memory, chat, export ADRs
  ↓
On new PR: Decision Check surfaces related decisions + review actions
```

Codexia uses a **quality-first** extraction pipeline: candidate detection, focused enrichment, and conservative gates that skip weak decisions rather than polluting memory.

Relationship types include `supersedes`, `contradicts`, `depends_on`, `evolves_from`, and more — detected conservatively with evidence requirements.

---

## Beta expectations

Please read before connecting your repo:

- **Observe mode only** for new beta workspaces — checks won't block merges
- **Sync first** — run **Sync** on merged PRs before expecting useful checks; empty memory means empty checks
- **Imperfect matches happen** — false positives are expected; feedback links on PR comments help us improve
- **Hosted SaaS** — this is not a self-host release; connect via the GitHub App on our platform

---

## Who it's for

- Engineering teams with meaningful PR discussion history
- Tech leads and staff engineers who care about architectural continuity
- Teams tired of re-litigating decisions that were already made in old PRs

---

## Tech (high level)

- **Frontend / API:** Next.js on Vercel
- **Worker:** Railway (BullMQ + Redis)
- **Database:** Supabase PostgreSQL + pgvector
- **Auth:** GitHub OAuth via Supabase
- **AI:** Multi-provider gateway (Groq, Gemini, Cerebras) with quality gates

---

## Open source

The full platform is **hosted SaaS during beta** — not open for self-hosting yet.

This repository is the public product README and screenshots. Application source is private during early beta.

---

## Contact

Questions, beta access, or feedback:

**[kapilmuni209@gmail.com](mailto:kapilmuni209@gmail.com)**

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/T1L121KCUA)

---

## Links

- **App:** [https://get-codexia.vercel.app/](https://get-codexia.vercel.app/)
- **Demo:** [https://get-codexia.vercel.app/demo](https://get-codexia.vercel.app/demo)

---

*Codexia — Remember why your code looks the way it does.*
