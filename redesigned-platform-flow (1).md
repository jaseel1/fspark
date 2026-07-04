# Financial Literacy 101 — Platform Flow v2 (PM Redesign)

**What changed vs v1 and why (read this first):**

| # | v1 problem | v2 fix |
|---|---|---|
| 1 | One 150-node monster diagram — unreadable, unprintable, no one owns it | **6 focused one-pagers**, each owned by one team, each fits an A4 landscape print |
| 2 | Meta/ads modeled as "Social Media Ads → Interactions" — no signal back to the ad platform | Proper **Meta Lead Ads + CAPI feedback loop** (Lead / Demo Scheduled / Demo Attended / Purchase events fired back) so the pixel learns who converts, CAC drops |
| 3 | No speed-to-lead SLA — leads rot in an inbox | **Under-5-minute WhatsApp auto-touch + under-30-minute human call SLA**, with an escalation path |
| 4 | Renewal pitched at the *final* session — far too late | **Renewal motion starts at Session 32** (80% mark), parent NPS checkpoint at Session 8 |
| 5 | Installments = reminder → suspend. Binary and churn-heavy | **Dunning ladder (D0/D3/D7/D10)** with human call before any suspension; suspension is the last step, not the second |
| 6 | Finance is a list of screens | **Two-ledger money map**: Revenue-In ledger and Payout-Out ledger with monthly reconciliation — the thing auditors and investors actually ask for |
| 7 | Parent treated as a notification target | **Parent value loop**: parent is the buyer; weekly WhatsApp progress proof is the retention engine |
| 8 | Teacher side has no health metrics | **Supply-side loop**: utilization %, rating, QA score → tiering → pay rate, plus capacity planning trigger |
| 9 | Exception paths tangled into main flow | Every diagram has a clean **happy path spine**; exceptions branch off with policy labels (who decides, in what timeframe) |

**KPI gates per stage** (put these on the dashboard, one owner each):

| Stage | Owner | North-star metric | Guardrail |
|---|---|---|---|
| Lead | Growth | Cost per booked demo | Speed-to-lead under 5 min |
| Demo | Scheduler + Demo mentors | Demo show rate ≥ 65% | Tutor no-show under 2% |
| Convert | Sales | Demo→Paid ≥ 25% | Refund rate under 5% |
| Deliver | Ops/Teachers | Session completion ≥ 92%/wk | Worksheet review before next session ≥ 90% |
| Retain | Parent Success | Month-over-month retention ≥ 95% | NPS at S8 ≥ 50 |
| Renew | Sales | Renewal ≥ 40% at S40 | Renewal pitched by S32 |

---

## Diagram 1 — North Star: the whole business on one page

```mermaid
flowchart LR
  A["ACQUIRE\nMeta Ads + WhatsApp + Organic"] --> B["BOOK\nDemo scheduled, under 5 min touch"]
  B --> C["DEMO\nShow rate ≥ 65%"]
  C --> D["CONVERT\nPaid: full or 4-session trial"]
  D --> E["ONBOARD\nAccounts, mentor, slot, kit — 48h SLA"]
  E --> F["DELIVER\n40-week core loop\nsession → worksheet → points → parent proof"]
  F --> G["RETAIN\nWeekly parent proof + NPS at S8\nDunning ladder on installments"]
  G --> F
  G --> H["RENEW\nPitch next track at S32"]
  H -->|"Re-enrol"| D
  H -->|"Graduate"| I(("Alumni +\nreferral loop"))
  I -.->|"Referral code"| A

  style A fill:#e8f0fe,stroke:#3366cc
  style D fill:#e6f7ee,stroke:#339955
  style F fill:#f0f0ff,stroke:#3333cc
  style H fill:#fff3e0,stroke:#cc8800
```

---

## Diagram 2 — Lead & Demo Funnel (Growth + Scheduler own this)

Meta-correct: lead events fire **back** to Meta via CAPI at every stage so campaign optimization targets *purchasers*, not form-fillers.

```mermaid
flowchart TD
  subgraph SRC["Lead Sources"]
    M1["Meta Lead Ad\nInstant Form"] 
    M2["WhatsApp click-to-chat ad"]
    M3["Website booking page"]
    M4["Referral code"]
  end

  M1 --> W1["Webhook → CRM lead created"]
  M2 --> W1
  M3 --> W1
  M4 --> W1
  W1 --> CAPI1[/"CAPI event: Lead"/]

  W1 --> T1["T+0 min: WhatsApp auto-reply\nintro video + demo booking link"]
  T1 --> T2{"Booked self-serve\nwithin 30 min?"}
  T2 -->|"Yes"| BK["Demo booked in demo-mentor pool"]
  T2 -->|"No"| T3["T+30 min SLA: Sales human call"]
  T3 --> T4{"Reached?"}
  T4 -->|"Yes, books"| BK
  T4 -->|"No"| T5["Drip: Day 1, 3, 7 WhatsApp\n+ Meta retargeting audience"]
  T5 --> T6{"Re-engages within 14 days?"}
  T6 -->|"Yes"| T1
  T6 -->|"No"| COLD["Cold pool — quarterly reactivation"]

  BK --> CAPI2[/"CAPI event: Schedule"/]
  BK --> Q1["Qualification tags on booking:\nchild age, board, timing, budget band"]
  Q1 --> R1["Reminder cadence:\nT-24h WhatsApp · T-1h WhatsApp · T-10min call"]

  R1 --> DS["Demo Session — Google Meet\n20-min sampler: Money and Its Meaning\nParent required on the call"]
  DS --> CAPI3[/"CAPI event: Demo Attended"/]

  DS --> NS{"Lead no-show?"}
  NS -->|"1st"| RB["One free rebook, auto-offered"] --> R1
  NS -->|"2nd"| COLD
  DS --> TNS{"Tutor no-show / link failure?"}
  TNS -->|"Yes"| APO["Apology + priority slot\nQA incident logged against platform"] --> R1

  DS --> RPT["Demo mentor files scorecard:\nengagement 1-5, fit, convert / pass"]
  RPT --> HOT{"Scorecard says?"}
  HOT -->|"Convert"| SC["Sales call within 24h\nwith scorecard in hand"]
  HOT -->|"Pass / unsure"| NUR["Nurture: recorded webinar +\nparent testimonials, 21-day sequence"]
  NUR -->|"Warms up"| SC
  NUR -->|"No"| COLD

  SC --> NEXT(["→ Diagram 3: Conversion"])

  style SRC fill:#e8f0fe,stroke:#3366cc
  style CAPI1 fill:#fff8e0,stroke:#cc8800
  style CAPI2 fill:#fff8e0,stroke:#cc8800
  style CAPI3 fill:#fff8e0,stroke:#cc8800
  style DS fill:#f0f0ff,stroke:#3333cc
```

---

## Diagram 3 — Conversion, Payment & Onboarding (Sales + Admin own this)

```mermaid
flowchart TD
  SC["Sales call — anchored on demo scorecard"] --> OFF{"Offer accepted?"}
  OFF -->|"Full pay"| PAYF["Full payment via gateway"]
  OFF -->|"Hesitant"| TRIAL["Paid trial: 4 sessions\ncredited against full fee if converts"]
  OFF -->|"No"| WB["Win-back sequence 21 days"] --> EXIT1(("Exit / cold pool"))

  PAYF --> CAPI4[/"CAPI event: Purchase + value"/]
  TRIAL --> CAPI4

  PAYF --> LED["Revenue-In ledger entry\nFinance /finance/payments"]
  TRIAL --> LED

  PAYF --> GW{"Gateway failure?"}
  GW -->|"Yes"| RTY["Retry link on WhatsApp →\nmanual UPI invoice fallback"] --> PAYF

  TRIAL --> TS["Trial sessions run — same mentor policy"]
  TS --> TD{"Converts by session 4?"}
  TD -->|"Yes"| BAL["Pays balance — same mentor, same slot"] --> LED
  TD -->|"Undecided"| GRC["7-day read-only grace + 1 sales call"] --> TD
  TD -->|"No"| WB

  LED --> ONB1["48-HOUR ONBOARDING SLA"]
  ONB1 --> ONB2["Parent + Student accounts\nAdmin links parent↔student /admin/users"]
  ONB2 --> ONB3["Credentials on WhatsApp\nsingle-login variant if shared device"]
  ONB3 --> MEN{"Demo mentor has slot capacity?"}
  MEN -->|"Yes — default"| MA["Demo mentor becomes mentor\ncontinuity = conversion insurance"]
  MEN -->|"No"| MB["Scheduler offers 2-3 mentor profiles\nparent picks — never force-assigned"]
  MA --> SLOT["Recurring weekly slot locked\nScheduler /scheduler/book"]
  MB --> SLOT
  SLOT --> KIT["Welcome kit + first worksheet batch dispatched\nShiprocket; address verified at checkout"]
  KIT --> ADDR{"Address verification fails?"}
  ADDR -->|"Yes"| FIXA["WhatsApp form to parent → re-verify"] --> KIT
  KIT --> INTL{"International — e.g. Dubai?"}
  INTL -->|"Yes"| IR["Intl route: digital-first kit,\nphysical follows in 2-3 weeks"]
  KIT --> DONE(["→ Diagram 4: Core Loop"])

  RFD{"Refund requested?"} 
  LED -.-> RFD
  RFD -->|"Within window"| RAPP["Admin approves → gateway refund\nledger reversal entry"]
  RFD -->|"Outside window / dispute"| RCOMP["Admin + Finance review →\ncredit compensation: makeup or webinar pass"]

  style CAPI4 fill:#fff8e0,stroke:#cc8800
  style ONB1 fill:#e6f7ee,stroke:#339955
  style LED fill:#e0ffe8,stroke:#009966
```

---

## Diagram 4 — Core Weekly Loop (Teachers + Parent Success own this)

The parent is the buyer. Every week must end with **proof of progress in the parent's WhatsApp** — that is the retention engine, not a nice-to-have.

```mermaid
flowchart TD
  R0["Reminders: T-24h parent WhatsApp\nT-1h student + mentor"] --> S1["Mentor opens session card /session/:id\nPPT + Teacher Guide preloaded"]
  S1 --> S2["Live session — Google Meet\nConnect-QA button visible to both sides"]
  S2 --> S3["Mentor marks attendance +\nscores 3 activities: 5 + 10 + 10 pts"]
  S3 --> S4["Session report filed before leaving card\nobjectives met, mood, follow-ups"]
  S4 --> AI["AI transcript pipeline"]
  AI --> PW["PARENT WHATSAPP SUMMARY\nwhat we learned, activity scores,\nnext worksheet, one mentor comment"]
  S4 --> WD["Worksheet auto-dispatched to student"]
  WD --> SU{"Student submits before next session?"}
  SU -->|"Yes"| MR["Mentor reviews + scores\nbefore next session — hard SLA"]
  SU -->|"No"| NUDGE["Auto-nudge D+2 → parent copy D+4"]
  NUDGE --> SU2{"Still nothing?"}
  SU2 -->|"Yes"| INC["Marked incomplete → parent notified\naffects points, never blocks the class"]
  MR --> PTS["Points + badges to ledger /my/rewards"]
  S3 --> PTS
  PTS --> RATE["Parent rates session 1-5 /my/ratings"]
  RATE --> NXT["Next week"] --> R0

  MRSLA{"Mentor review SLA missed?"}
  MR -.-> MRSLA
  MRSLA -->|"Yes"| ESC1["Flag to QA + Scheduler\ncounts against mentor tier"]

  PTS --> REDEEM["Parent redeems points for merch\nvendor fulfilment + tracking"]
  REDEEM --> OOS{"Out of stock / dispute?"}
  OOS -->|"Yes"| ADR["Admin resolution + credit back"]

  MILE1{"Session 8?"} 
  NXT -.-> MILE1
  MILE1 -->|"Yes"| NPS["Parent NPS survey + progress call\ndetractors → Parent Success callback in 48h"]
  MILE2{"Session 32?"}
  NXT -.-> MILE2
  MILE2 -->|"Yes"| RENEW["Renewal motion opens:\nprogress report + next-track pitch\n(→ Diagram 6)"]

  style PW fill:#e6f7ee,stroke:#339955,stroke-width:3px
  style S2 fill:#f0f0ff,stroke:#3333cc
  style NPS fill:#fff3e0,stroke:#cc8800
  style RENEW fill:#fff3e0,stroke:#cc8800
```

---

## Diagram 5 — Exceptions, Scheduling & QA (Scheduler + QA own this)

Policy labels on every branch: **who decides, in what timeframe.**

```mermaid
flowchart TD
  subgraph RESCH["Rescheduling policy"]
    A1{"Change requested?"}
    A1 -->|"Over 24h before, same-mentor slot free"| A2["Self-serve rebook — no human"]
    A1 -->|"Over 24h, no same-mentor slot"| A3["Scheduler assigns substitute\nparent may decline → week paused, schedule resumes"]
    A1 -->|"Under 24h by student"| A4["Auto NO-SHOW\nsession forfeited — no makeup\nstated in T-24h reminder"]
    A1 -->|"By mentor, any time"| A5["Scheduler notified → substitute assigned\nmentor strike logged; 3 strikes = tier review"]
  end

  subgraph FAULT["Platform-fault protection"]
    B1{"Mentor no-show / Meet crash / QA terminates?"}
    B1 -->|"Platform fault"| B2["Credit ledger issues makeup pass\ncan exceed 1-per-week limit\nQA incident auto-logged"]
  end

  subgraph CHANGE["Mentor change requests"]
    C1{"Who is asking?"}
    C1 -->|"Student/parent wants new mentor"| C2["Scheduler review under 48h → reassign"]
    C1 -->|"Mentor wants student removed — behaviour"| C3["QA review → reassign or escalate to Admin"]
    C1 -->|"Mentor quits"| C4["Reassignment workflow:\naffected parents pick new slot from\navailable pool — self-serve, not manual"]
    C1 -->|"Mentor wants routine change"| C5["Only via Scheduler — routine lock"]
  end

  subgraph QA["QA & Safety — always-on"]
    Q1["Signals in: chat keyword/AI flag ·\ntranscript anomaly · rating ≤ 2★ ·\nConnect-QA button · missed-review flags"]
    Q1 --> Q2["QA inbox /qa/inbox — severity low/med/high"]
    Q2 --> Q3["Audit /qa/audit/:id\nreport + recording + worksheet + ratings"]
    Q3 --> Q4{"Outcome"}
    Q4 -->|"Low"| Q5["Note to mentor — closes"]
    Q4 -->|"Medium"| Q6["Mentor coaching + 2-week re-audit"]
    Q4 -->|"High"| Q7["Session suspension option +\nAdmin escalation if unresolved 72h"]
    Q8["Proactive: sampled live drop-ins /qa/schedule\ntarget 5% of weekly sessions"]
    Q9["Safety hard rule: any child-safety flag →\ninstant session end + Admin same-day"]
  end

  subgraph WSEX["Worksheet / logistics exceptions"]
    W1{"Physical kit late by session day?"}
    W1 -->|"Yes"| W2["Auto-unlock view-only PDF — class never blocked"]
    W1 -->|"RTO / failed delivery"| W3["Vendor reship + address re-verification"]
    W4["Upload before unlock date → button time-locked"]
  end

  style QA fill:#ffe8e8,stroke:#cc0000
  style Q9 fill:#ffcccc,stroke:#cc0000,stroke-width:2px
  style FAULT fill:#fff8e0,stroke:#cc8800
```

---

## Diagram 6 — Money Map & Renewal (Finance + Sales own this)

Two ledgers, one reconciliation. Every rupee in and out is one of these arrows.

```mermaid
flowchart TD
  subgraph IN["REVENUE-IN LEDGER /finance/payments"]
    P1["Full payments"] --> RL["Revenue ledger"]
    P2["Trial payments + balance top-ups"] --> RL
    P3["Installments"] --> RL
    P4["Renewals — next track"] --> RL
    RL --> RREC["Refunds / chargebacks — reversal entries"]
  end

  subgraph DUN["Installment dunning ladder"]
    D0["D0 due: auto WhatsApp reminder"] --> D3x{"Paid by D+3?"}
    D3x -->|"No"| D3["D+3: second reminder + easy-pay link"]
    D3 --> D7x{"Paid by D+7?"}
    D7x -->|"No"| D7["D+7: Parent Success human call\noffer split / date shift"]
    D7 --> D10x{"Paid by D+10?"}
    D10x -->|"No"| D10["Suspend access; slot held 14 days\nsessions pause — never mid-week cutoff"]
    D10 --> RES{"Pays within 14 days?"}
    RES -->|"Yes"| BACK["Resume same mentor + slot"]
    RES -->|"No"| CHN["Churn → exit interview +\npartial-refund / credit-retention policy"]
  end

  P3 --- D0

  subgraph OUT["PAYOUT-OUT LEDGER /finance/earnings"]
    E1["Completed sessions × hourly rate\nrate on mentor profile /finance/rates"] --> PL["Payout ledger per mentor"]
    E2["Tier multiplier: rating + QA score +\nutilization → Bronze/Silver/Gold rate"] --> PL
    E3["Deductions: verified no-show strikes"] --> PL
    PL --> PAYRUN["Monthly payout run — 1st week"]
    V1["Vendor invoices: print, courier, merch"] --> VP["Vendor payments"]
  end

  RL --> REC["MONTHLY RECONCILIATION\nRevenue-in minus payouts minus vendor\nminus refunds = gross margin /admin/reports"]
  PL --> REC
  VP --> REC
  REC --> KPI["Investor pack: MRR, collection rate,\nCAC vs LTV, mentor cost %, refund %"]

  subgraph RNW["Renewal motion — opens at Session 32"]
    R1["Auto progress report:\n40-week scorecard, points, worksheets"] --> R2["Parent Success call — pitch next track"]
    R2 --> R3{"Decision by Session 38"}
    R3 -->|"Renews"| R4["Next-track payment → Revenue ledger\nsame mentor honoured if available"]
    R3 -->|"Undecided"| R5["Final sessions 39-40 + certificate ship\n+ 14-day alumni-price window"]
    R3 -->|"Exits"| R6["Graduate: certificate + referral code\nreferral = 1 free session per converted lead"]
  end
  R4 --> RL

  style REC fill:#e0ffe8,stroke:#009966,stroke-width:3px
  style DUN fill:#fff3e0,stroke:#cc8800
  style RNW fill:#f8f0ff,stroke:#9933cc
```

---

## How to view & print

1. **mermaid.ai / mermaid.live** — paste each ```mermaid block separately (6 clean diagrams instead of one wall). Export each as SVG/PNG.
2. **Print pack** — each diagram is sized to fit **A4 landscape**; print the 6 pages plus the two tables at the top as the cover sheet. That's your ops handbook.
3. **Notion / GitHub / Obsidian** — this whole `.md` file renders all six diagrams natively; drop it in as the living doc.
4. Owners: put Diagram 2 on the Growth wall, 3 on Sales, 4 on Ops/Teacher, 5 on Scheduler+QA, 6 on Finance. Diagram 1 is for leadership/investors.
