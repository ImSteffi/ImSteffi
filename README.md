# Steven Kristjan Rekand

Software engineer. Thymos OÜ - software company.

## How I work

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420}}}%%
flowchart TB
    subgraph S1[" "]
        direction LR
        D["<b>1. Define</b><br/>Spec-driven intake"] -.- D1["Idea, grilled into a GitHub issue<br/>Intake: go or no-go<br/>Spec: what done looks like, as tests"]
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

A GitHub issue becomes a spec, agents build it on a branch, reviewers check it, and I decide what gets merged.
Nothing goes to a live product without my click. Each job is logged, so I can see where it waits on me.

## Projects

### Tenzo - 3D tours from phone photos
Turns phone photos of a home or a space into a 3D tour you can walk through in a browser. For people selling or showing a property.
Live at [tenzo.ee](https://tenzo.ee). Code: [ImSteffi/tenzo](https://github.com/ImSteffi/tenzo) (site and viewer).

### Report helper for fire-safety inspectors (in progress)
An inspector describes a defect and gets the matching clauses from Estonian regulations, then a draft line for the report.
Tested on 31 questions, the right clause was in the top 5 for 24. Code private for now.

### Ticket helper for Estonian theatres
Watches theatre ticket sites and helps buy tickets. Steps that need a person (captcha, seat, payment) are sent to the phone as a link.
Private, personal project.

### Build and review setup for my repos
The flow above, used in 3 of my repos. So far 39 jobs, 37 merged pull requests.
Private repos. Early design of a next version: [ImSteffi/foundry](https://github.com/ImSteffi/foundry).

### Sales emails for a client
Wrote first emails and replies to prospects for a small company. A person checked every message before it was sent.
Private, client work.

## Contact

[LinkedIn](https://www.linkedin.com/in/steven-kristjan-rekand) · [thymos.ee](https://thymos.ee)
