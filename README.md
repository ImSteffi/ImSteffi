# Hi, I'm Steven

AI engineer. I build software with agents: an issue gets grilled into a spec, agents build and review it, and a human decides what ships.
Founder of Thymos OÜ (Estonia). Looking for AI Engineer / Agent Engineer / Applied AI Engineer roles.

## How I work

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420}}}%%
flowchart TB
    subgraph S1[" "]
        direction LR
        D["<b>1. Define</b><br/>Spec-driven intake"] -.- D1["Idea, then a grill where I answer the questions<br/>GitHub issue<br/>Intake: accept / needs info / reject, risk rating<br/>Spec-writer: testable acceptance criteria"]
    end
    subgraph S2[" "]
        direction LR
        B["<b>2. Build</b><br/>Build-review loop<br/>(evaluator-optimizer)"] -.- B1["Builder: branch, tests, draft PR<br/>Gate: tests and checks<br/>4 parallel reviewers: code, security, UI, UX<br/>Findings go back to the builder until all pass"]
    end
    subgraph S3[" "]
        direction LR
        C["<b>3. Decide</b><br/>Human-in-the-loop<br/>merge gate"] -.- C1["Approver: escalate, or auto-merge<br/>(low risk, pilot repo only)<br/>Human: merge or send back"]
    end
    subgraph S4[" "]
        direction LR
        L["<b>4. Learn</b><br/>Observability and<br/>feedback loop"] -.- L1["Every job logged: rounds, findings, tokens, human touches<br/>Metrics show where human attention is the bottleneck<br/>Lessons go back into the factory rules and step 1"]
    end
    S1 --> S2 --> S3 --> S4
    classDef stage fill:#1f2937,stroke:#60a5fa,stroke-width:2px,color:#fff
    classDef detail fill:none,stroke:#9ca3af,stroke-dasharray:5 5
    class D,B,C,L stage
    class D1,B1,C1,L1 detail
    style S1 fill:none,stroke:none
    style S2 fill:none,stroke:none
    style S3 fill:none,stroke:none
    style S4 fill:none,stroke:none
```

The human decides at three points: in the grill, where I answer the questions that turn a vague idea into a scope; on intake results that come back as "needs info"; and at the end, where every PR on a live product waits for my merge click.
Agents never merge to production on their own. On one personal repo I ran a pilot where the approver may merge low-risk jobs.
Every job logs rounds, review findings, tokens and every human touch, so I can see where my attention is the bottleneck.

## Toolkit

Skills and agents I wrote or adapted for Claude Code. Public toolkit repo coming soon.

| Tool | What it does |
|---|---|
| `factory` + `factory-setup` | Software factory: GitHub issue to reviewed PR (flow above). Adapted from [zazencodes software-factory v2](https://github.com/zazencodes/zazencodes-season-3/tree/main/src/software-factory-claude-code-v2) (GPLv3); I added one-command setup per repo, per-job metrics and the auto-merge pilot |
| `katsevabrik` | Experiment factory: hypothesis, one change, gate, blind review against a fixed baseline, keep or archive, lesson logged |
| `field-guide` | Market or tech research split into 4 parallel agent lanes, each writes a cited chapter, then one verdict page |
| `parallel` | Splits a long task into independent lanes for background agents; the main session keeps the serial part |
| `floorplan-sc` + `sc-master` | Floor plan to walkable 3D tour: Blender model, AI room images, World Labs Atlas reconstruction, accuracy and coverage gates |
| `photoreal-check` | Scores AI interior images on a fixed rubric and routes each defect to a fix (3D shape, material, prompt) |
| `video-to-4d` | Fixed-camera video of one person to a 4D Gaussian splat scene you can orbit in the browser |
| `think` | Forces a slow, high-effort pass on a decision: options, weak spots, one recommendation |
| Project brain (`aju`) | One markdown file per project with state, decisions and open items, updated from session logs so every new agent session starts with context |

Related public repo: [ImSteffi/foundry](https://github.com/ImSteffi/foundry), early design of a factory that builds and maintains other factories.

## Projects

### Software factory, measured
- **Problem:** agents can write code fast, but review and merge decisions pile up on one person.
- **Built:** the factory above, set up in 3 product repos, with a metrics script that reads every job log.
- **Result:** 39 jobs, 37 merged PRs. 35 jobs escalated to me, 31 of them only because of the "human merges" rule, not because something was wrong. Reviewers caught 19 findings that the builder fixed before merge. Median wait for my first response: 11 min and 15 min in the two busiest repos. (from `factory/bin/metrics`, 17.12.2026)
- **Link:** private repos. case study coming soon

### Law-search RAG for fire-safety inspections (in progress)
- **Problem:** an inspector writing an inspection report has to find the exact legal clause behind every finding.
- **Built:** hybrid semantic + keyword search (bge-m3 dense and sparse, Postgres + pgvector) over Estonian laws (Riigi Teataja), one chunk per numbered clause with source reference. Local search page: type or dictate the defect (local Whisper), get 5 matching clauses, a local Qwen model drafts the report line from the clauses you pick. Licensed standards stay on local models only.
- **Result:** 5 laws, 586 chunks, correct clause in top 5 for 24 of 31 test questions (77%). Test answers are not yet confirmed by the domain expert; eval set and report-line quality are still being worked on.
- **Link:** code private for now

### Walkable 3D tours from phone photos (Gaussian splats)
- **Problem:** property and venue owners want a tour buyers can walk through in a browser, without hiring a scanning crew.
- **Built:** web platform where the client uploads phone photos per floor plan point; the platform runs 3D Gaussian splat reconstruction and publishes a shareable tour with floor-to-floor teleports. Second pipeline for homes that are not built yet: floor plan to Blender model to AI room images to World Labs Atlas to splat, with agent teams per room.
- **Result:** live at [app.tenzo.ee](https://app.tenzo.ee). Landing page main-thread blocking cut from 123 s to 0.4 s and download from 56 MB to 15.5 MB by replacing live splat viewers with video. First floor-plan-only apartment: 7 rooms, 81 images.
- **Code:** [ImSteffi/tenzo](https://github.com/ImSteffi/tenzo) (site and splat viewer; the reconstruction platform stays private)

### Ticket helper with a human in the loop
- **Problem:** buying theatre tickets across Estonian theatres is slow for a non-technical user.
- **Built:** watcher, search page and purchase flow (TypeScript, Playwright, Telegram bot). Steps that need a person (captcha, seat choice, payment) are sent to the user's phone as a Telegram link; nothing bypasses blocks or captchas.
- **Result:** built mostly by the factory: 34 jobs, 33 merged PRs, 503 tests.
- **Link:** private, personal project

### AI sales agent
- **Problem:** a small company needed outbound sales without a sales team.
- **Built:** agent that researched prospect websites, wrote personalised emails, handled replies, booked meetings and drafted quotes with travel costs looked up on the web. Tested on 50 invented client replies; no quote went out without a human check.
- **Result:** used in live outreach for a client; every reply and quote went through a human check before sending.
- **Link:** private, client work

## Stack

Python, TypeScript, Next.js, React, Java Spring Boot, PostgreSQL + pgvector, Docker Compose, Playwright, PyTorch, CUDA, gsplat, Blender, Claude Code, Claude / OpenAI / Gemini APIs, local models (Whisper, Qwen, bge-m3), GitHub Actions.

## Contact

[LinkedIn](https://www.linkedin.com/in/steven-kristjan-rekand) · [thymos.ee](https://thymos.ee)
