# All 283 claims

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Each row records a property at the tested revision. These counts describe the selected claims. They cannot measure the percentage of correct code. The [interactive matrix and CSV](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay) include tools, domains, assumptions and evidence paths.

```mermaid
pie showData
    title Claims by verdict at 0ae7d50
    "Formally verified" : 85
    "Conditionally verified" : 78
    "Bounded verification" : 61
    "Counterexample found" : 34
    "Not verified" : 25
```

| Result | Rows | Read the claims |
| --- | ---: | --- |
| Formally verified | 85 | [View rows](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Formal) |
| Conditionally verified | 78 | [View rows](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Conditional) |
| Bounded verification | 61 | [View rows](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Bounded) |
| Counterexample found | 34 | [View rows](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Witnesses) |
| Not verified | 25 | [View rows](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Open) |

## From a request to a file

```mermaid
flowchart TD
    A["Read marks, crop and audio"] --> B["Preview the planned outputs"]
    B --> C["Calculate a nominal rate"]
    C --> D{"Does the profile accept it?"}
    D -->|No| E["Report a profile error"]
    D -->|Yes| F["Encode a temporary file"]
    F --> G{"Does its byte count fit?"}
    G -->|Yes| H["Publish once"]
    G -->|No| I["Retry within the limit"]
    I -->|Attempt available| F
    I -->|Exhausted| J["Keep the smallest valid file and warn"]
    J --> H
```

This is the proposed Target Size path. The experiment passed the rate to the encoder manually. See [#46](https://github.com/valery-kirichenko/clip-chopper/issues/46) and [#218](https://github.com/valery-kirichenko/clip-chopper/issues/218) for the feature and retry policy.

## State graphs

| Explored graph | States | Transitions | Terminal states | Deliberate faults |
| --- | ---: | ---: | ---: | ---: |
| Publication | 350 | 390 | 194 | 6 |
| Cleanup | 22 | 24 | 7 | 2 |
| Editor session | 3768 | 11710 | 780 | 12 |

```mermaid
flowchart LR
    A["Reserve"] --> B["Ready"]
    B --> C{"Last cancellation check"}
    C -->|Stop| D["Clean up owned files"]
    C -->|Permit| E["Move into place"]
    E --> F{"History enabled?"}
    F -->|No| G["File ready"]
    F -->|Yes| H["Append history"]
    H -->|Success| G
    H -->|Failure| I["File ready with warning"]
```

This diagram shows the publication decision. The [protocol study](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Protocol) covers the bounds and assumptions. A stop after permission may arrive too late for the move.
