# CSS323 Software Engineering — Exam Cheatsheet
# Covers: SQA, Software Testing, White-Box Testing, Software Project Management

---

## 1. SOFTWARE QUALITY ASSURANCE (SQA)

### 1.1 Key Definitions

| Term | 1-line definition |
|---|---|
| Quality of conformance | Degree design specs are followed during construction |
| Quality control | Inspections/tests to ensure conformance (reactive) |
| Quality assurance (QA) | Auditing/reporting to support proactive management decisions (process-level) |
| Verification | "Building it right?" — spec conformance |
| Validation | "Building the right thing?" — user needs |
| Defect Density | Defects / Size (KLOC or FP) |
| POFOD | Failures / Demands (per-request failure rate) |
| ROCOF | Failures / Operational time units |
| MTTF | Total operating time / Number of failures |
| MTBF | MTTF + MTTR |
| MTTR | Mean time to repair/restore |
| Availability | MTBF / (MTBF + MTTR) |
| Reliability (lecture) | MTBF / (1 + MTBF) |

### 1.2 ISO 9126 Quality Characteristics (6)

Functionality, Reliability, Usability, Efficiency, Maintainability, Portability

### 1.3 Cost of Quality — 4 Categories

| Category | Timing | Examples |
|---|---|---|
| Prevention | Before defects | Planning, FTR, training |
| Appraisal | During production | Inspection, testing |
| Internal failure | Before delivery | Rework, repair |
| External failure | After delivery | Warranty, help-line, returns |

**Rule**: External failure costs 10–100x more per defect than prevention.

### 1.4 SQA Activities (6)

1. Prepare SQA plan
2. Participate in process description
3. Review engineering activities for compliance
4. Audit designated work products
5. Ensure deviations are documented and resolved
6. Record noncompliance, report to management

### 1.5 Formal Technical Reviews (FTR) — Exam Rules

| Rule | Value |
|---|---|
| Team size | 3–5 people |
| Preparation per person | ≤ 2 hours |
| Meeting duration | < 2 hours |
| Focus | Product, not producer |
| Output | Issues list; accept/reject decision |

**Roles**: Presenter (producer), Coordinator (leader), Recorder, Reviewers

**Peer reviews catch ~80% of all errors**; applies to requirements, design, code.

### 1.6 Reliability Formulas

```
MTTF = Total operating time / # failures
MTBF = MTTF + MTTR
Availability = MTBF / (MTBF + MTTR)
Reliability   = MTBF / (1 + MTBF)
Defect Density = # defects / size (KLOC)
```

**Example**: MTTF=200h, MTTR=8h → Availability = 200/(200+8) = 96.15%

### 1.7 Statistical QA — Pareto Principle

80% of defects trace to 20% of causes. Fix the "vital few" causes first.

### 1.8 CMMI Maturity Levels

| Level | Name | Key Characteristic |
|---|---|---|
| 1 | Initial | Chaotic, individual heroes |
| 2 | Managed | Project management in place; repeatable |
| 3 | Defined | Org-wide defined processes; proactive |
| 4 | Quantitatively Managed | Measured and statistically controlled |
| 5 | Optimizing | Continuous process improvement |

**TSP ≈ CMMI Level 5 for teams. PSP = individual-level discipline.**

### 1.9 SQA Exam Traps

- ROCOF = per time unit; POFOD = per demand — read carefully
- Defect Density: convert LOC to KLOC (5000 LOC = 5 KLOC)
- Availability uses MTBF and MTTR as separate quantities
- Prevention = BEFORE production; Appraisal = DURING; External = AFTER delivery

---

## 2. SOFTWARE TESTING

### 2.1 Core Distinctions

| Concept | One-liner |
|---|---|
| Verification | Conform to spec ("right way") |
| Validation | Meet user needs ("right product") |
| Validation testing | Show system meets requirements |
| Defect testing | Expose faults and defects |
| Regression testing | Rerun old tests after changes |
| Static testing | No execution (inspections) |
| Dynamic testing | Execute with test data |

**Testing can reveal presence of errors; it CANNOT prove absence.**

### 2.2 Inspections vs. Dynamic Testing

| Aspect | Inspections | Dynamic Testing |
|---|---|---|
| System runs? | No | Yes |
| Error masking | No | Yes |
| Incomplete systems | Yes | Needs harnesses |
| Non-functional | Cannot check | Can check |

Both are complementary — use both.

### 2.3 Testing Stages (Pyramid)

```
Unit Testing  -->  Component Testing  -->  System Testing  -->  Release Testing  -->  User Testing
```

| Stage | Who | Method |
|---|---|---|
| Unit | Dev team | White+black box |
| Component | Dev team | Interface testing |
| System | Dev team | Black box, use-cases |
| Release | Separate team | Black box from spec |
| User (Alpha) | Users at dev site | Structured feedback |
| User (Beta) | External users at own site | Real-world exposure |
| Acceptance (UAT) | Customer | Accept/reject decision |

### 2.4 Equivalence Partitioning (EP) + BVA

**EP**: Identify valid/invalid partitions; one test per partition is sufficient.
**BVA**: Test at exact boundary, one below, one above.

For range 1–100:
- EP partitions: {x<1} (invalid), {1..100} (valid), {x>100} (invalid)
- BVA test points: **0, 1, 2** (lower boundary) and **99, 100, 101** (upper boundary)
- EP representative: any value inside valid range, e.g., **50**

### 2.5 Interface Error Types

| Type | Cause |
|---|---|
| Interface misuse | Caller passes wrong parameters |
| Interface misunderstanding | Caller has wrong assumptions about callee |
| Timing errors | Components run at different speeds; stale data |

### 2.6 Test-Driven Development (TDD) — Red-Green-Refactor

1. Write failing test (red) → 2. Write minimal code (green) → 3. Refactor → repeat

Benefits: Code coverage, regression testing, simplified debugging, living documentation.

### 2.7 Testing Exam Traps

- Testing cannot prove absence of defects — ALWAYS true
- Release testing = black-box (from spec, not code)
- Alpha = developer site; Beta = user's own site
- BVA: exact boundary + one below + one above (3 points per boundary)
- TDD: test FIRST, then code

---

## 3. WHITE-BOX TESTING

### 3.1 White-Box vs. Black-Box

| Aspect | White-Box | Black-Box |
|---|---|---|
| Basis | Internal code structure | External specification |
| Also called | Structural, glass-box | Functional, behavioral |
| Level | Unit, component | System, acceptance |

### 3.2 Coverage Hierarchy (weakest → strongest)

```
Statement Coverage
  < Branch Coverage            (subsumes Statement)
  < Condition Coverage
  < Branch/Condition Coverage  (subsumes both)
  < Compound Condition (MCC)   (2^n combos for n conditions)
  < Path Coverage              (strongest, impractical for loops)

Data-flow:
  All-Defs < All-Uses < All-DU-Paths < Path Coverage

All-Uses subsumes Branch Coverage (p-uses cover branch predicates)
```

### 3.3 V(G) — Cyclomatic Complexity (3 Formulas)

```
V(G) = E - N + 2       (E=edges, N=nodes)
V(G) = P + 1           (P=predicate/decision nodes)
V(G) = number of regions in planar CFG (including outer region)
```

**Threshold**: V(G) ≤ 10 = simple/low risk; 11–20 = moderate; >20 = high risk; >50 = redesign.

**V(G) = minimum number of test cases for basis path testing.**

**Example**: E=8, N=7 → V(G) = 8-7+2 = **3**; P=2 → V(G) = 2+1 = **3** ✓

### 3.4 Basis Path Testing Procedure

1. Draw CFG
2. Compute V(G) — number of basis paths required
3. Select baseline path (normal execution)
4. Create additional paths by flipping ONE decision at a time from baseline
5. Design test case for each path
6. Guarantee: 100% statement + 100% branch coverage

**Loop rule**: While body executed at most once; repeat-until at most twice in a basis path.

### 3.5 Loop Coverage — 6 Cases

| Iterations | Purpose |
|---|---|
| 0 | Skip body entirely; check preconditions |
| 1 | Lower bound; initialization check |
| 2 | Loop re-initialization check |
| t (typical) | Typical middle behavior |
| max | Upper valid bound |
| max+1 | Overflow/exceed bound behavior |

### 3.6 Data-Flow Testing Terms

| Term | Definition |
|---|---|
| Definition (def) | Variable appears on LHS of assignment, input stmt, or call-by-ref param |
| c-use | Computational use: RHS of assignment, function argument, output |
| p-use | Predicate use: variable appears in branch condition |
| Def-clear path | Path from def to use where variable is not redefined |
| DU-pair | (def node d, use node/edge u) with def-clear path |
| All-Defs | Every def of every variable reaches at least one use |
| All-Uses | Every def of every variable reaches every use |

**All-Defs can be satisfied without satisfying All-Uses.**

### 3.7 White-Box Exam Traps

- Three V(G) formulas must all agree — if they don't, recount E, N, or P
- Exit node is a node — include it in N count
- Each branch outcome = one edge (2 edges per if-statement)
- Basis paths = exactly V(G) — no more, no less
- p-use = in branch condition; c-use = everywhere else
- Infeasible DU-pair: exists formally but no test can execute it
- Compound condition: n conditions → 2^n combinations needed

---

## 4. SOFTWARE PROJECT MANAGEMENT (SPM)

### 4.1 Financial Metrics

```
Net Profit = Total Income - Total Costs
Payback Period = Initial Investment / Annual Net Cash Flow  (or cumulative cash flow)
ROI = (Average Annual Profit / Total Investment) x 100%
PV = Cash Flow_t x 1/(1+r)^t      (r=discount rate, t=year)
NPV = sum of all PV values
```

**NPV rules**: >0 accept; <0 reject; higher discount rate = lower NPV.
**Year 0 discount factor = 1** (never discount year 0 cash flows).

**ROI example**: 5-year profit=50K, investment=100K → avg annual profit=10K → ROI = 10K/100K x 100 = **10%**

### 4.2 Critical Path Method

```
Forward pass: EF = ES + Duration
Backward pass: LS = LF - Duration
Slack = LS - ES = LF - EF
Critical path: all activities with Slack = 0
Project duration = length of longest path (critical path)
```

**Traps**: Longest path = critical (not shortest). Multiple critical paths possible.

### 4.3 PERT Formulas

```
te = (a + 4m + b) / 6      (expected time; a=optimistic, m=most likely, b=pessimistic)
σ  = (b - a) / 6           (standard deviation)
σ² = ((b - a) / 6)²        (variance)
T_path = Σ te              (sum of expected times along path)
σ²_path = Σ σ²_i           (sum of variances; NOT sum of σ)
Z = (T_D - T_path) / σ_path
```

**Common Z values**:

| Z | Probability |
|---|---|
| 0.0 | 50.00% |
| 0.5 | 69.15% |
| 1.0 | 84.13% |
| 1.5 | 93.32% |
| 2.0 | 97.72% |
| 2.5 | 99.38% |
| 3.0 | 99.87% |

**Traps**: Factor of 4 on m is critical. Add VARIANCES (not σ). Z=0 → 50% probability.

### 4.4 Function Points

**UFP Weight Table**:

| Type | Simple | Average | Complex |
|---|---|---|---|
| EI (External Input) | 3 | 4 | 6 |
| EO (External Output) | 4 | 5 | 7 |
| EQ (External Inquiry) | 3 | 4 | 6 |
| ILF (Internal Logical File) | 7 | 10 | 15 |
| EIF (External Interface File) | 5 | 7 | 10 |

```
UFP = Σ (count x weight) for all function types
TDI = sum of 14 GSC scores (each 0–5; range 0–70)
VAF = 0.65 + (0.01 x TDI)          (range 0.65–1.35)
AFP = UFP x VAF
```

**TDI=35 → VAF=1.00 (neutral); TDI=0 → VAF=0.65; TDI=70 → VAF=1.35**

14 GSCs: data comms, distributed processing, performance, heavily-used config, transaction rate, online data entry, end-user efficiency, online update, complex processing, reusability, installation ease, operational ease, multiple sites, facilitate change.

### 4.5 COCOMO

```
PM   = a x (KLOC)^b          (effort in person-months)
TDEV = c x (PM)^d            (duration in months; c=2.5 always)
Staff = PM / TDEV
PM_adj = PM_basic x EAF      (intermediate: EAF = product of all cost-driver multipliers)
```

**Coefficients**:

| Project Type | a | b | c | d |
|---|---|---|---|---|
| Organic | 2.4 | 1.05 | 2.5 | 0.38 |
| Semi-detached | 3.0 | 1.12 | 2.5 | 0.35 |
| Embedded | 3.6 | 1.20 | 2.5 | 0.32 |

b > 1 means effort grows super-linearly (diseconomies of scale). Embedded is most super-linear.

### 4.6 Earned Value Management (EVM)

**Core terms**:

| Symbol | Full name | Also called | Meaning |
|---|---|---|---|
| PV | Planned Value | BCWS | What you planned to complete by now |
| EV | Earned Value | BCWP | Value of work actually done (at planned cost) |
| AC | Actual Cost | ACWP | What you actually spent |
| BAC | Budget at Completion | — | Total planned budget |

**Formulas**:

```
CV  = EV - AC          (>0 under budget; <0 over budget)
SV  = EV - PV          (>0 ahead of schedule; <0 behind)
CPI = EV / AC          (>1 efficient; <1 inefficient)
SPI = EV / PV          (>1 ahead; <1 behind)
EAC = BAC / CPI        (default; assumes current CPI continues)
EAC = AC + (BAC - EV)  (variant 2: remaining at planned rate)
ETC = EAC - AC         (remaining cost to complete)
VAC = BAC - EAC        (>0 under; <0 over budget at completion)
```

**Example**: BAC=200K, PV=120K, EV=100K, AC=110K
- CV=-10K (over budget); SV=-20K (behind)
- CPI=0.909; SPI=0.833
- EAC=200K/0.909=220K; ETC=110K; VAC=-20K

**EVM Traps**: CV/SV negative = bad. ETC is remaining COST not remaining work time. Units must match.

### 4.7 Risk Management

```
Risk Exposure = Likelihood x Impact    (both scored 1–10)
```

**Strategies**: Avoidance (prevent occurrence), Minimization (reduce impact), Contingency (pre-plan response)

**Process**: Identify → Analyze → Plan → Monitor

**Risk categories**: Technology, People, Organisational, Requirements, Estimation, Tools

### 4.8 Resource Scheduling

| Constraint | Strategy |
|---|---|
| Time-constrained | Resource smoothing (use slack to level peaks) |
| Resource-constrained | Parallel method: delay by min-slack, min-duration, min-ID priority |

---

## QUICK REFERENCE — ALL KEY FORMULAS

### SQA / Reliability

| Formula | Expression |
|---|---|
| MTTF | Total time / # failures |
| MTBF | MTTF + MTTR |
| Availability | MTBF / (MTBF + MTTR) |
| Reliability (lecture) | MTBF / (1 + MTBF) |
| Defect Density | # defects / size (KLOC) |

### White-Box / Coverage

| Formula | Expression |
|---|---|
| V(G) formula 1 | E - N + 2 |
| V(G) formula 2 | P + 1 |
| V(G) formula 3 | # regions (planar graph) |
| Safe threshold | V(G) ≤ 10 |
| Compound conditions | 2^n test cases for n conditions |

### PERT

| Formula | Expression |
|---|---|
| Expected time | te = (a + 4m + b) / 6 |
| Std deviation | σ = (b - a) / 6 |
| Variance | σ² = ((b - a) / 6)² |
| Path variance | σ²_path = Σ σ²_i |
| Z-score | Z = (T_D - T_path) / σ_path |

### Function Points

| Formula | Expression |
|---|---|
| VAF | 0.65 + (0.01 x TDI) |
| AFP | UFP x VAF |
| VAF range | 0.65 (TDI=0) to 1.35 (TDI=70) |

### COCOMO

| Formula | Expression |
|---|---|
| Basic Effort | PM = a x (KLOC)^b |
| Duration | TDEV = 2.5 x (PM)^d |
| Staffing | PM / TDEV |
| Intermediate | PM_adj = PM_basic x EAF |

### EVM

| Formula | Expression |
|---|---|
| CV | EV - AC |
| SV | EV - PV |
| CPI | EV / AC |
| SPI | EV / PV |
| EAC (default) | BAC / CPI |
| EAC (v2) | AC + (BAC - EV) |
| ETC | EAC - AC |
| VAC | BAC - EAC |

### Financial

| Formula | Expression |
|---|---|
| ROI | (Avg Annual Profit / Total Investment) x 100% |
| PV | Cash Flow_t x 1/(1+r)^t |
| Net Profit | Total Income - Total Costs |
| Risk Exposure | Likelihood x Impact |
| Critical Path | Longest path (Slack = 0) |
| Slack | LS - ES = LF - EF |

---

## TOP 20 EXAM RULES

1. Testing proves PRESENCE of errors; CANNOT prove absence.
2. V(G) = E-N+2 = P+1 = # regions — all three must match.
3. V(G) ≤ 10 is the safe complexity threshold.
4. Critical path = LONGEST path, not shortest.
5. PERT te uses factor 4 on m; never use (a+m+b)/3.
6. Path VARIANCE = sum of variances (not sum of sigma).
7. Z=0 → 50% probability; deadline at expected time is 50/50.
8. AFP = UFP x VAF; TDI=35 → VAF=1.00 (neutral).
9. Year 0 NPV discount factor = 1.0 (never discount year 0).
10. CV negative = over budget; SV negative = behind schedule.
11. CPI/SPI < 1 is BAD; > 1 is good.
12. EAC = BAC/CPI (default); ETC = EAC - AC.
13. Risk Exposure = Likelihood x Impact (1–10 scale each).
14. Release testing = BLACK-BOX from spec (separate team).
15. Alpha = developer site; Beta = user's own site.
16. BVA: test at boundary, one below, one above (3 points).
17. EP: one test per partition is sufficient.
18. All-Uses subsumes Branch Coverage (via p-uses).
19. All-Defs does NOT imply All-Uses.
20. Loop coverage requires 6 cases: 0, 1, 2, t, max, max+1.
