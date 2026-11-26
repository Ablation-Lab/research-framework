# Example: A street tool library

> A filled-in copy of [`TEMPLATE.md`](../TEMPLATE.md). It shows how the framework is used on a research question. **The project is invented for this example,** and so are its source and figures. Nothing in the claims ledger is shown yet, because the made-up study hasn't run.

## 1. Core question

| | |
|---|---|
| **Question** | Does a street tool library cut how many rarely used tools households buy, compared with a swap noticeboard at the same running cost, and can its lending rules be tuned to keep borrowing up? |
| **Why it matters** | A library needs a shed, volunteers and insurance. If a free noticeboard where neighbours offer tools does as well, the extra structure isn't worth it. |
| **What counts as an answer** | A comparison at matched running cost showing whether the library cuts purchases more than the noticeboard, and more than doing nothing. Tuning is the second half: whether rules tuned on some streets keep borrowing up on a street they weren't tuned on. |
| **Out of scope** | Power tools that need training, selling tools, and whether owning fewer tools is good for people. |
| **Main measure of success** | Rarely used tools bought per household over six months, at the same running cost, with expensive tools counted separately and broken or unreturned tools counted against. |
| **Budget and time limits** | Same running cost per street for every setup. Total spend and timeline fixed before starting; rescope if either runs out. |

## 2. Research map

| Branch | Type | How it links to the core question | Status | Next step |
|---|---|---|---|---|
| Library versus noticeboard | core | Tests whether a staffed library cuts purchases more than neighbours offering tools on a board. | open | Run both on matched streets at the same cost. |
| Library size by street type | core | A library may only pay off where houses are close together, so size is tested per street type. Each street's library runs on its own; a separate run shares one catalogue between streets to measure spill-over. | open | Sort streets into terraces, mixed and detached; run 20, 50 and 100 tools on each. |
| Tuning the lending rules | core | Tests whether lending rules improve when changes are kept only if borrowing rises. Includes short loans, long loans and mixed rules, so tuning shows whether loan length matters. | open | Tune on four streets; score the final rules on a street not used for tuning. |
| Do-nothing baseline | supporting | Without it, a fall in purchases could just be the season or prices. A made-up council survey suggests purchases fall in winter anyway. | challenged | Compare every street with matched streets that get nothing, over the same months. |
| Who records the loans | supporting | The loan record decides what the study sees. A volunteer may miss quick loans; a self-service log may miss honest returns. | open | Every library uses the same fixed sign-out sheet. Compare record-keeping options separately. |
| Returns and damage | supporting | Lending more isn't enough if tools come back broken, or if an average hides one expensive tool going missing. | open | Count late, broken and unreturned tools; count expensive tools separately. |
| A repair night | tangent | A monthly evening where neighbours fix tools together. Would show whether repair builds trust, but doesn't change the core answer. | open | Small side event after the main months, results kept separate. |
| Garden-produce swaps | parked | Swapping vegetables, not lending tools. Different question. | parked | See parked ideas. |
| Signs in other languages | parked | Whether signs in more than one language change who borrows. | parked | See parked ideas. |

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420}}}%%
flowchart TD
    Q["Core question: Does a street tool library cut how many rarely used tools households buy, compared with a swap noticeboard at the same running cost, and can its lending rules be tuned to keep borrowing up?"]

    Q --> C1["Library versus noticeboard"]
    Q --> C2["Library size by street type"]
    Q --> C3["Tuning the lending rules"]

    C1 --> S1["Do-nothing baseline<br/>(challenged)"]
    C2 --> S1
    C3 --> S2["Who records the loans"]
    C1 --> S3["Returns and damage"]
    C2 --> S3

    Q --> T1["A repair night<br/>(side event)"]
    Q -.-> P1["Garden-produce swaps<br/>(own project)"]
    Q -.-> P2["Signs in other languages<br/>(future work)"]

    classDef question fill:#24292f,stroke:#8c959f,color:#ffffff
    classDef core fill:#0969da,stroke:#0550ae,color:#ffffff
    classDef supporting fill:#1a7f37,stroke:#116329,color:#ffffff
    classDef tangent fill:#fff1c2,stroke:#9a6700,color:#3b2300
    classDef parked fill:#eaeef2,stroke:#6e7781,color:#424a53,stroke-dasharray:5 5

    class Q question
    class C1,C2,C3 core
    class S1,S2,S3 supporting
    class T1 tangent
    class P1,P2 parked
```

## 3. Rein-in test

| Idea | Changes the answer? | Misleading if left out? | Testable now? | Decision |
|---|---|---|---|---|
| Do-nothing baseline | no | yes | yes | Follow (supporting). |
| Who records the loans | no | yes | yes | Follow (supporting). Fixed sign-out sheet for all libraries. |
| Returns and damage | no | yes | yes | Follow (supporting). |
| Tool quality (are borrowed tools good enough to use?) | yes | yes | no | Limitation: we count loans and purchases, not whether the job got done. |
| A repair night | no | no | yes | Tangent: side event only, kept separate. |
| Garden-produce swaps | no | no | no | Park: own project. |
| Signs in other languages | no | no | no | Park: future work. |

## 4. Evidence log

| Claim | Source link | Supports or challenges | How close to my setup | Confidence |
|---|---|---|---|---|
| Household tool purchases may fall in winter whatever a street does. Across the council's survey, purchases dropped by about a third from October to January, with or without a sharing scheme. | *Invented for this example:* a council's household survey (no real source) | Challenges the claim that a library is what cuts purchases | Partial | Medium |

| Source | What's different from my setup | Test that would settle it |
|---|---|---|
| The council survey (invented) | It asked about all tools, not rarely used ones. It covered one town only, and it didn't record whether anyone borrowed instead. Related, but not the same. | Library against matched do-nothing streets over the same months, same cost. Include noticeboard-only streets to separate the library's effect from simply talking about sharing. |

## 5. Objections ("why not just...?")

| Objection | Why it's fair | Test that answers it |
|---|---|---|
| Why not just put up a noticeboard? | Neighbours may lend just as well with no shed or volunteers. | Noticeboard streets at matched running cost. |
| Why not just count loans? | More loans can mean the same few people borrowing. | Count purchases per household, and broken and unreturned tools. |
| Why not just let the volunteers keep the records? | A volunteer can miss quick loans or have favourites. | One fixed sign-out sheet for all libraries. Other options (a volunteer's notebook, a self-service log, a phone app) are compared separately. |
| Why not just stock expensive tools? | A few big items might look good and cost the most. | Count expensive tools separately, and include small, large and mixed stocks. |
| Won't tuned rules just suit the streets they were tuned on? | Tuning can learn one street's habits. | Score the final rules on a street not used for tuning. |
| Won't streets copy each other? | One popular library can make nearby streets look alike. | Each street's library runs on its own; a separate run tests a shared catalogue. |

## 6. Claims ledger

| Shown (our own results) | Expected (hypothesis or published research, not yet tested by us) | Being tested (run planned or underway) |
|---|---|---|
| None yet. | Purchases may fall in winter anyway (the invented council survey). | A library cuts purchases more than a noticeboard. |
| | | Libraries pay off mainly on close-packed streets. |
| | | A library beats a noticeboard, and doing nothing, at the same running cost. |
| | | Tuned lending rules keep borrowing up on a street they weren't tuned on. |
| | | Loan length matters more than stock size. |
| | | Record-keeping choice changes what the study sees. |

## 7. Parked ideas

| Idea | Why parked | Could become |
|---|---|---|
| Garden-produce swaps | A different question: swapping food, not lending tools. | Own project |
| Signs in other languages | Doesn't change the core answer and needs a new set of streets. | Future work |

## 8. Checkpoints

**Weekly**
- [ ] Every open branch still links to the core question.
- [ ] The repair night hasn't grown beyond a side event.
- [ ] Spend and timeline on track.

**After new evidence**
- [ ] Logged with how close it is to this setup.
- [ ] Do-nothing baseline status updated if it bears on the season.

**Before publishing**
- [ ] The shown column holds only our own results.
- [ ] The council survey is described accurately: all tools, one town, no borrowing recorded.
- [ ] Limitations listed: tool quality not scored; main runs use one fixed sign-out sheet; results hold only for the street types tested.
