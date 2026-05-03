# Software Engineering — Comprehensive Final Exam Study Guide
# CSS323 | Covers: SQA, Software Testing, White-Box Testing, Software Project Management

---

## Table of Contents

1. [Software Quality Assurance (SQA)](#1-software-quality-assurance-sqa)
   - 1.1 Quality Fundamentals
   - 1.2 Quality Costs
   - 1.3 SQA Activities
   - 1.4 Formal Technical Reviews (FTR)
   - 1.5 Statistical Quality Assurance & Pareto Principle
   - 1.6 Software Reliability Metrics (POFOD, ROCOF, MTTF, MTBF, MTTR, Availability)
   - 1.7 Software Safety
   - 1.8 Process Improvement: CMMI, PSP, TSP
   - 1.9 Exam Tips & Common Traps — SQA

2. [Software Testing](#2-software-testing)
   - 2.1 Core Concepts: Verification vs. Validation
   - 2.2 Inspections vs. Dynamic Testing
   - 2.3 Stages of Testing
   - 2.4 Unit Testing & Test Strategies
   - 2.5 Equivalence Partitioning & Boundary Value Analysis
   - 2.6 System & Release Testing
   - 2.7 Test-Driven Development (TDD)
   - 2.8 User Testing: Alpha, Beta, Acceptance
   - 2.9 Defect Density
   - 2.10 Exam Tips & Common Traps — Testing

3. [White-Box Testing](#3-white-box-testing)
   - 3.1 Definition & Relationship to Black-Box Testing
   - 3.2 Logic Coverage Hierarchy
   - 3.3 Control Flow Graphs (CFG)
   - 3.4 Cyclomatic Complexity (V(G)) — All Three Formulas
   - 3.5 Basis Path Testing — Full Walkthrough
   - 3.6 Loop Coverage
   - 3.7 Data-Flow Testing: Definitions, Uses, DU-Pairs
   - 3.8 Data-Flow Coverage Criteria: All-Defs, All-Uses
   - 3.9 Coverage Subsumption Hierarchy
   - 3.10 Exam Tips & Common Traps — White-Box Testing

4. [Software Project Management (SPM)](#4-software-project-management-spm)
   - 4.1 Step-Wise Project Planning Overview
   - 4.2 Cost-Benefit Analysis: Net Profit, Payback, ROI, NPV
   - 4.3 Work Breakdown Structure (WBS)
   - 4.4 Activity Networks & Critical Path Method (CPM)
   - 4.5 Project Estimation Overview
   - 4.6 PERT — Expected Time, Variance, Standard Deviation, Z-score
   - 4.7 Function Points (FP) — UFP, VAF, AFP
   - 4.8 COCOMO — Basic, Intermediate
   - 4.9 Earned Value Management (EVM) — PV, EV, AC, CV, SV, CPI, SPI, EAC, ETC, VAC
   - 4.10 Risk Management — Identification, Analysis, Risk Exposure
   - 4.11 Resource Scheduling & Constraints
   - 4.12 Exam Tips & Common Traps — SPM

---

---

# 1. Software Quality Assurance (SQA)

## 1.1 Quality Fundamentals

**Quality** is the characteristic that distinguishes the grade of excellence or superiority of a process, product, or service. In software engineering the word has several precise meanings depending on context.

**Quality of conformance** — the degree to which design specifications are followed during the manufacturing (coding/construction) of the product. If a spec says the login screen must respond within 2 seconds and it does, conformance quality is met.

**Quality control** — the series of inspections, reviews, and tests used to ensure conformance of a work product to its specifications. This is reactive: you inspect something that already exists.

**Quality assurance (QA)** — the auditing and reporting procedures used to provide management with data needed to make proactive decisions. This is process-level: QA asks "are we following our defined processes?"

### ISO 9126 Quality Model (1991)

The ISO 9126 model breaks software quality into six characteristics [supplementary — slides contain diagram]:

| Characteristic | Plain-language meaning |
|---|---|
| Functionality | Does it do what it should? |
| Reliability | Does it stay up and work without failure? |
| Usability | Is it easy to use? |
| Efficiency | Does it use resources economically? |
| Maintainability | Is it easy to change? |
| Portability | Can it run in different environments? |

### Quality Trilogy (Juran)

The Juran trilogy states quality management consists of three interrelated processes [supplementary — slides contain diagram]:
1. **Quality planning** — identify customers and their needs; design to meet those needs.
2. **Quality control** — evaluate actual performance; compare to goals; act on the difference.
3. **Quality improvement** — establish infrastructure; identify and address deficiency causes.

---

## 1.2 Quality Costs

Quality costs are not just the cost of testing — they span four categories:

| Category | What it includes | When incurred |
|---|---|---|
| **Prevention costs** | Quality planning, formal technical reviews, test equipment, training | Before defects occur |
| **Appraisal costs** | In-process inspection, equipment calibration, testing | During production |
| **Internal failure costs** | Rework, repair, failure mode analysis | Found before delivery |
| **External failure costs** | Complaint resolution, product return & replacement, help line support, warranty work | Found after delivery |

**Key principle**: Money spent on prevention is almost always cheaper than money spent on external failure. Defects found after release cost 10–100× more to fix than defects found during design.

---

## 1.3 SQA Activities

SQA is conducted by an SQA group (not the developers). The group's six main activities:

1. **Prepare SQA plan** for the project.
2. **Participate in developing the software process description** — what process will be followed.
3. **Review software engineering activities** to verify compliance with the defined process.
4. **Audit designated work products** to verify compliance with the defined process.
5. **Ensure deviations** in software or work products are documented and resolved per documented procedures.
6. **Record noncompliance** evidence and report to management.

### SQA Plan Structure

An SQA plan has these major sections:

| Section | Content |
|---|---|
| Management | SQA's place in the organization |
| Documentation | All work products produced during the software process |
| Standards, practices, conventions | Applicable standards and metrics |
| Reviews and audits | Overview of reviews/audits to be conducted |
| Test | References test plan; defines test record keeping |
| Problem reporting & corrective action | Procedures for reporting, tracking, resolving errors |
| Other | Tools, change control, record keeping, training, risk management |

---

## 1.4 Formal Technical Reviews (FTR)

**Formal Technical Review (FTR)** — a structured review meeting (walkthrough or inspection) conducted by software engineers for software engineers, with the purpose of finding defects before they propagate to later stages.

### FTR Rules (memorize these for exam)

- Involves **3 to 5 people** (including reviewers).
- Advance preparation: **no more than 2 hours per person**.
- Duration of review meeting: **less than 2 hours**.
- Focus is on a **discrete, complete work product** (not a fragment).
- **The product is under review, not the producer** — questions should help the producer discover their own errors.
- A **recorder** writes down all significant issues raised.
- Reviewers **decide to accept or reject** the work product.

### Review Roles

| Role | Responsibility |
|---|---|
| Presenter (producer) | Walks reviewers through the product |
| Coordinator (review leader) | Organizes the meeting; maintains order |
| Recorder | Documents events; builds paper trail |
| Reviewers | QA staff, maintenance staff, user representative, others |

### Why Peer Reviews?

- Catches **80% of all errors** if done properly.
- Catches **both coding and design errors**.
- Enforces organizational standards.
- Serves as training and knowledge transfer.

### When to Perform Reviews

- When analysis is complete.
- When design is complete.
- After first compilation.
- After first test run.
- After all test runs.
- Any time a complete work product is produced.

---

## 1.5 Statistical Quality Assurance & Pareto Principle

**Statistical Quality Assurance** process:

1. Collect and categorize information about software defects.
2. Trace each defect back to its underlying cause.
3. Apply the **Pareto principle**: 80% of defects can be traced to 20% of the causes — isolate the "vital few" causes.
4. Correct the problems that caused the defects.

**Pareto principle in practice**: If you have 100 defects coming from 15 different root causes, roughly 80 defects (80%) will come from 3 causes (20% of 15). Fix those 3 causes first.

---

## 1.6 Software Reliability Metrics

**Software reliability** is defined as the probability of failure-free operation of a computer program in a specified environment for a specified time period.

### Key Reliability Metrics

#### POFOD — Probability of Failure on Demand

> POFOD = number of failures / number of demands

**Example**: POFOD = 0.001 means for every 1,000 service requests, the system fails once.

**Interpretation**: Used when requests/demands are the unit of measurement (e.g., a database query system).

---

#### ROCOF — Rate of Fault Occurrence

> ROCOF = number of failures / number of operational time units

**Example**: ROCOF = 0.02 means 2 failures per 100 operational time units (or 2 failures per hour if time is in hours).

---

#### MTTF — Mean Time to Failure

**MTTF** (Mean Time to Failure) — average time between observed failures. In some sources this is the same as MTBF when repairs return the system to an as-new state.

> MTTF = total operating time / number of failures

**Example**: System runs 1,000 hours and fails 5 times.
> MTTF = 1,000 / 5 = **200 hours**

---

#### MTBF — Mean Time Between Failures

**MTBF** (Mean Time Between Failures) — average time from one failure to the next, including repair time.

> MTBF = MTTF + MTTR

Where **MTTR** (Mean Time to Repair) is the average time to fix a failure and restore service.

**Example**: MTTF = 200 hours, MTTR = 4 hours.
> MTBF = 200 + 4 = **204 hours**

---

#### Availability

**Availability** — the fraction of time the system is operational.

> **Availability = MTBF / (MTBF + MTTR)**

Alternative form (since MTBF = MTTF + MTTR):

> **Availability = MTTF / (MTTF + MTTR)**

**Worked Example**:

Given: MTTF = 200 hours, MTTR = 4 hours.

Step 1: MTBF = MTTF + MTTR = 200 + 4 = 204 hours

Step 2: Availability = MTBF / (MTBF + MTTR) = 204 / (204 + 4) = 204 / 208 = **0.9808** (98.08%)

Wait — let us re-check using the standard formula from the slides:

> Availability = MTBF / (MTBF + MTTR)

Here MTBF and MTTR are separate quantities. Typical exam usage:
- MTBF = 200 hours (given directly), MTTR = 8 hours
- Availability = 200 / (200 + 8) = 200 / 208 = **0.9615** (96.15%)

**Edge case**: If MTTR = 0 (instant repair), availability = MTBF / MTBF = 1.0 (100%). If MTTF = 0, availability = 0.

---

#### Reliability (from slides)

The slides give:

> **Reliability = MTBF / (1 + MTBF)**

This is a simplified formula. Treat it as given by your lecturer. When MTBF is large, reliability approaches 1.

**Example**: MTBF = 99 hours.
> Reliability = 99 / (1 + 99) = 99 / 100 = **0.99**

**Edge case**: MTBF = 0 → Reliability = 0 / 1 = 0 (system is always failing).

---

### Time Units for Reliability Measurement

| Time Unit | When to Use |
|---|---|
| Raw execution time | Non-stop systems running continuously |
| Calendar time | Systems with regular usage patterns |
| Number of transactions | Transaction-oriented demand systems |

---

### Defect Density

**Defect Density** — a metric for how many defects are found per unit of code size.

> **Defect Density = Number of Defects / Size (KLOC or Function Points)**

Where KLOC = thousands of lines of code.

**Example**: A module has 320 lines of code (0.32 KLOC) and 8 defects.
> Defect Density = 8 / 0.32 = **25 defects per KLOC**

**Interpretation**: Lower is better. Industry average is roughly 1–25 defects/KLOC depending on quality level and stage.

---

## 1.7 Software Safety

**Software safety** is an SQA activity that focuses on identifying potential hazards that may cause a software system to fail and ensuring those hazards are controlled.

**Hazard** — a condition that could lead to an accident or unacceptable outcome.

Key idea: Software **reliability** asks "how often does it fail?", while software **safety** asks "when it fails, does it cause harm?"

### Safety Assurance Strategies

| Strategy | Description |
|---|---|
| Hazard avoidance | Design to prevent the hazard arising at all |
| Accident avoidance | Detect hazardous states and prevent accidents |
| Protection systems | If accident occurs, minimize consequences |

### Validation Perspectives

| Type | Key Questions |
|---|---|
| Reliability validation | Does measured reliability meet spec? Is it good enough for users? |
| Safety validation | Does system operate without accidents? Are consequences minimized? |
| Security validation | Is system secure against external attack? |

---

## 1.8 Process Improvement: CMMI, PSP, TSP

### CMMI — Capability Maturity Model Integration

**CMMI** (Capability Maturity Model Integration) is a framework that helps organizations improve their processes. It provides a structured path from chaotic processes to continuously improving processes.

#### CMMI Maturity Levels

| Level | Name | Characteristics |
|---|---|---|
| 1 | Initial | Process is informal and unpredictable. Success depends on individuals. |
| 2 | Managed | Project management system is in place; performance is repeatable. |
| 3 | Defined | SE and management processes are defined and integrated. |
| 4 | Quantitatively Managed | Product and process are quantitatively controlled. |
| 5 | Optimizing | Process improvement is institutionalized. |

#### CMMI-DEV Process Areas by Maturity Level (key for exam)

| Level | Key Process Areas |
|---|---|
| 2 | Requirements Management, Project Planning, Project Monitoring & Control, Configuration Management, Measurement & Analysis, Process & Product QA, Supplier Agreement Management |
| 3 | Requirements Development, Technical Solution, Product Integration, Verification, Validation, Risk Management, Integrated Project Management, Organizational Process Focus, Organizational Process Definition, Organizational Training, Decision Analysis and Resolution |
| 4 | Organizational Process Performance, Quantitative Project Management |
| 5 | Causal Analysis and Resolution, Organizational Performance Management |

### PSP — Personal Software Process

**PSP** (Personal Software Process) trains individual engineers to:
- Use defined methods to do their work.
- Use data to plan and manage their work.

PSP essential elements:
- **Performance measures** — tracking your own defects, time, size.
- **Estimating and planning skills**.
- **Quality management skills**.

### TSP — Team Software Process

**TSP** (Team Software Process) extends PSP to teams. Goal: build quality products within cost and schedule constraints by:
- Building teams quickly and reliably.
- Optimizing team performance throughout a project.
- Accelerating process improvement.

Think of TSP as equivalent to a CMMI maturity level 5 process for teams.

---

## 1.9 Exam Tips & Common Traps — SQA

- **Availability formula**: Availability = MTBF / (MTBF + MTTR). Do not confuse MTBF with MTTF. If the problem gives you MTTF and MTTR, compute MTBF = MTTF + MTTR first, then plug in.
- **Reliability formula from slides**: Reliability = MTBF / (1 + MTBF). This is the simplified lecture version; in some textbooks it is e^(-λt). Use the lecture formula unless told otherwise.
- **ROCOF vs POFOD**: ROCOF is per time unit; POFOD is per demand/request. Read the problem carefully.
- **Defect density units**: If size is given in LOC (not KLOC), convert. 5,000 LOC = 5 KLOC.
- **Pareto principle**: Always "80% of defects from 20% of causes" — not 80/20 of code or people.
- **Prevention vs. appraisal costs**: Prevention is BEFORE production; appraisal is DURING; internal failure is BEFORE delivery; external failure is AFTER delivery.
- **FTR size**: 3–5 people, ≤ 2 hours preparation per person, ≤ 2 hours meeting.
- **CMMI levels 1–5**: Level 1 = chaos, Level 5 = optimizing. Exams often ask which level has which process areas.

---

---

# 2. Software Testing

## 2.1 Core Concepts: Verification vs. Validation

| Concept | Question it answers | What it checks |
|---|---|---|
| **Verification** | "Are we building the product right?" | Software conforms to its specification |
| **Validation** | "Are we building the right product?" | Software does what the user actually requires |

**Critical point**: Testing can reveal the **presence** of errors — it **cannot** demonstrate the **absence** of all errors.

### Validation Testing vs. Defect Testing

| Type | Purpose | Successful test means... |
|---|---|---|
| **Validation testing** | Show system meets requirements | System operates as intended |
| **Defect testing** | Expose faults and defects | System performs incorrectly, revealing a defect |

---

## 2.2 Inspections vs. Dynamic Testing

| Aspect | Software Inspections (Static) | Software Testing (Dynamic) |
|---|---|---|
| What is analyzed | Source representation (code, design docs, requirements) | Executing the system with test data |
| System must run? | No — can be done before implementation | Yes |
| Applies to | Requirements, design, code, config, test data | Running system |
| Error masking | No — errors do not hide each other | Yes — one error can mask another |
| Incomplete systems | Yes — with no extra cost | Requires test harnesses |
| Non-functional properties | Cannot check performance, usability, etc. | Can check |

**Bottom line**: Inspections and testing are **complementary** — both should be used. They are not opposing techniques.

---

## 2.3 Stages of Testing

```
Development Testing  -->  Release Testing  -->  User Testing
(dev team)               (separate team)         (users/customers)
```

### Development Testing

Conducted by the development team; three sub-levels:

| Level | What is tested | Focus |
|---|---|---|
| **Unit testing** | Individual functions, methods, or classes | Functionality of individual units |
| **Component testing** | Several integrated units forming a composite component | Component interfaces |
| **System testing** | All (or most) components integrated | Component interactions, emergent behavior |

### Release Testing

- Done by a **separate team** not involved in development.
- Primarily **black-box** — tests derived from system specification only.
- Goal: convince the supplier the system is good enough for external use.
- Includes performance testing and stress testing.

### User Testing

- Conducted by users or customers in their own environment.
- Essential because real environments have influences that cannot be replicated in a test lab.

---

## 2.4 Unit Testing & Test Strategies

### Unit Testing

**Unit testing** is the process of testing individual components in isolation. It is a defect testing process.

Two kinds of unit test cases:
1. **Normal operation tests** — verify the component works as expected with normal inputs.
2. **Abnormal input tests** — use unusual/boundary inputs to check error handling.

### Partition Testing (Equivalence Partitioning)

**Equivalence partition (equivalence class / equivalence domain)** — a group of inputs that the program should handle in the same way.

**Process**:
1. Identify valid and invalid equivalence classes from input conditions.
2. Write one test case for each class (do not test all values within a class — the assumption is they behave the same).

**Example**: A function accepts integers 1–100.
- Valid partition: {1, 2, ..., 100} — test with, say, 50.
- Invalid partition (below): {x | x < 1} — test with 0 or -5.
- Invalid partition (above): {x | x > 100} — test with 101.

### Boundary Value Analysis (BVA)

Test at the **edges** of equivalence partitions, not just the middle. For range 1–100:
- Test: 0, 1, 2 (lower boundary and just below/above)
- Test: 99, 100, 101 (upper boundary and just below/above)

**Rationale**: Most defects cluster at boundaries (off-by-one errors, fencepost errors).

### Testing Guidelines for Sequences

- Test sequences of only a single value.
- Test sequences of different sizes.
- Access the first, middle, and last elements.
- Test with sequences of zero length (empty input).

---

## 2.5 Interface Testing

**Interface types** between components:

| Interface Type | Description |
|---|---|
| Parameter interface | Data passed between methods/procedures |
| Shared memory interface | Block of memory shared between procedures |
| Procedural interface | Subsystem encapsulates procedures called by other subsystems |
| Message passing interface | Subsystems request services from each other |

**Interface errors**:
- **Interface misuse**: Calling component makes an error (e.g., parameters in wrong order).
- **Interface misunderstanding**: Caller embeds incorrect assumptions about callee behavior.
- **Timing errors**: Components operate at different speeds; stale data is accessed.

---

## 2.6 System & Release Testing

**System testing** tests emergent behavior — behavior that only appears when components interact. It is a collective process.

**Use-case testing**: Use cases developed during requirements become the basis for system test cases. Each use case forces several components to interact.

**Performance testing**: Steadily increase load until performance becomes unacceptable.

**Stress testing**: Deliberately overload the system to test failure behavior.

---

## 2.7 Test-Driven Development (TDD)

**TDD process** (red-green-refactor cycle):

1. Identify a small increment of functionality to implement.
2. Write an automated test for that functionality (test fails initially — "red").
3. Implement just enough code to make the test pass ("green").
4. Refactor the code.
5. Move to the next increment.

**Benefits of TDD**:

| Benefit | Explanation |
|---|---|
| Code coverage | Every code segment has at least one test |
| Regression testing | Test suite built incrementally; reruns on every change |
| Simplified debugging | Failing test pinpoints the newly written problematic code |
| System documentation | Tests describe what the code should do |

**Regression testing** — testing that changes have not broken previously working code. With automated tests, all tests rerun on every change.

---

## 2.8 User Testing: Alpha, Beta, Acceptance

| Type | Who tests | Where | Purpose |
|---|---|---|---|
| **Alpha testing** | Users + development team | Developer's site | Early feedback during development |
| **Beta testing** | External users | User's own environment | Expose real-world issues before release |
| **Acceptance testing (UAT)** | Customers | Customer environment | Decide if system is ready for deployment |

**Acceptance testing process** (steps):
1. Define acceptance criteria (ideally in contract).
2. Plan acceptance tests.
3. Derive acceptance tests.
4. Run acceptance tests.
5. Negotiate test results.
6. Accept or reject system.

**Agile and acceptance testing**: In agile, the user/customer is embedded in the team and defines tests. There is no separate acceptance testing process — tests run automatically when changes are made.

---

## 2.9 Defect Density (revisited in testing context)

> **Defect Density = Total Defects Found / Size**

Size is usually KLOC (thousands of lines of code) or function points (FP).

**Worked Example**:
- A system has 15,000 lines of code (15 KLOC).
- Testing reveals 45 defects.
- Defect Density = 45 / 15 = **3 defects per KLOC**

**What it tells you**: Modules with high defect density are candidates for redesign or extra testing focus.

---

## 2.10 Exam Tips & Common Traps — Testing

- **Verification vs. Validation**: "Building it right" = Verification (spec conformance); "Building the right thing" = Validation (user needs).
- **Testing cannot prove absence of defects** — this is a classic exam statement that is always TRUE.
- **Regression testing** is rerunning old tests after changes — not finding new bugs.
- **Release testing is black-box** — it is derived from the specification, not the code.
- **Alpha vs. Beta**: Alpha = developer site with users; Beta = user's own site without developer present.
- **Equivalence partitioning**: One test per partition is sufficient (in principle). Don't test all values.
- **Boundary values**: Always test at the exact boundary, one below, and one above.
- **Unit, component, system**: These are levels of testing, not types of test technique.
- **TDD order**: Test first, then code. Not the other way around.

---

---

# 3. White-Box Testing

## 3.1 Definition & Relationship to Black-Box Testing

**White-box testing** (also called structural testing or glass-box testing) — testing based on analysis of the internal logic of the software (design, code structure). Expected results still come from requirements — the internal view only guides how tests are designed.

| Aspect | White-Box Testing | Black-Box Testing |
|---|---|---|
| Basis for test design | Internal code/design structure | External specification / requirements |
| Knowledge needed | Source code | None (only spec) |
| Defect types found | Logic errors, unreachable code, incorrect paths | Requirement mismatches, missing features |
| Also called | Structural testing, glass-box | Functional testing, behavioral testing |
| Primary level of testing | Unit, component | System, acceptance |

**Important**: White-box testing is a **technique for designing tests** — it is not itself a level of testing (it applies primarily at unit and component levels).

---

## 3.2 Logic Coverage Hierarchy

Coverage types, ordered from weakest to strongest:

```
Statement Coverage
    ↓ (weakest → stronger)
Branch Coverage
    ↓
Condition Coverage
    ↓
Branch/Condition Coverage
    ↓
Compound Condition Coverage (Multiple Condition Coverage)
    ↓
Path Coverage (strongest, often impractical)
```

### Statement Coverage (Node Coverage)

**Statement coverage** requires that each statement (node in the control flow graph) is executed at least once.

- Simplest form.
- **Does not** guarantee all branches are tested.

### Branch Coverage (Edge Coverage)

**Branch coverage** requires that each branch (edge/decision outcome) is traversed at least once, and every entry point is taken at least once.

**Relationship**: Branch coverage **subsumes** statement coverage (assuming no dead code). If you achieve branch coverage, you automatically achieve statement coverage.

- If dead code (unreachable code) exists, statement coverage is unachievable without modifying the program. We always assume no dead code unless stated otherwise.

### Condition Coverage

A branch predicate may have **multiple conditions** joined by AND/OR. Condition coverage requires each individual condition to be True at least once and False at least once.

**Example**:
```
if (Y <= 0) OR (X = 0) then ...
```
This has two conditions: (Y <= 0) and (X = 0). Condition coverage requires each to be T and F.

**Relationship**: Condition coverage normally (but not always) subsumes branch coverage. In the absence of short-circuit evaluation issues, achieving condition coverage implies branch coverage.

### Branch/Condition Coverage

Requires **both** branch coverage and condition coverage. Subsumes both.

### Compound Condition Coverage (Multiple Condition Coverage)

Requires all combinations of condition values at every branch statement to be covered. For n conditions in one predicate, you need 2^n test cases.

**Example**: `if (A) or (B)` — 2 conditions → 4 combinations: (T,T), (T,F), (F,T), (F,F).

Subsumes Branch/Condition Coverage regardless of evaluation order.

**Short-circuit evaluation problem**: If the compiler uses short-circuit evaluation (e.g., if A is True in `A OR B`, B is never evaluated), some condition combinations may be untestable.

### Path Coverage

**Path coverage** requires that all program paths (from entry to exit) are traversed at least once.

- Strongest form of logic coverage.
- **Impractical** when loops are present (infinite paths possible).
- Leads to alternative strategies: Loop Coverage, Basis Path Coverage, Data-Flow Coverage.

---

## 3.3 Control Flow Graphs (CFG)

A **Control Flow Graph (CFG)** represents the flow of control through a program.

- **Nodes**: represent statements or blocks of sequential statements.
- **Edges**: represent flow of control (sequential, branching, loop-back).
- **Predicate nodes**: decision points (if, while, for, case) — nodes with more than one outgoing edge.
- **Entry node**: start of the program.
- **Exit node**: end of the program.

**How to draw a CFG**:
1. Number each statement or group of sequential statements.
2. Draw a node for each.
3. Draw edges for each possible transfer of control.
4. If-then: one edge for True branch, one for False branch.
5. While loop: one edge back to the loop condition (back edge), one edge to exit.

**Example CFG for**:
```
1. read(X, Y)
2. if Y <= 0 then
3.   Y := -Y
4. end if
5. while Y > 0 do
6.   read(X)
7.   Y := Y - 1
8. end while
9. output(X)
```

Nodes: 1, 2, 3, 4, 5, 6, 7, 8, 9
Edges: 1→2, 2→3 (Y≤0 true), 2→4 (Y≤0 false), 3→4, 4→5, 5→6 (Y>0 true), 5→9 (Y>0 false), 6→7, 7→8, 8→5 (loop back), 9→exit

---

## 3.4 Cyclomatic Complexity V(G) — All Three Formulas

**Cyclomatic complexity V(G)** — a software metric that measures the number of linearly independent paths through a program. Developed by Thomas J. McCabe Sr. in 1976.

"Linearly independent" means a path that introduces at least one new edge not covered by other independent paths in the basis set.

### Formula 1: Edges and Nodes

> **V(G) = E − N + 2**

Where:
- **E** = number of edges in the control flow graph
- **N** = number of nodes in the control flow graph

### Formula 2: Regions

> **V(G) = number of regions in the planar graph**

When you draw a CFG on paper, count all enclosed regions (areas bounded by edges and nodes) **plus** the outer (unbounded) region.

### Formula 3: Predicate Nodes

> **V(G) = P + 1**

Where:
- **P** = number of predicate nodes (decision nodes — nodes with more than one outgoing edge)

All three formulas give the same result for a valid CFG. Use whichever is easiest given the information in the problem.

---

### Worked Example: Cyclomatic Complexity

Consider this program:

```
1. read(A, B, C)
2. if A > B then
3.   max := A
4. else
5.   max := B
6. end if
7. if max < C then
8.   max := C
9. end if
10. print(max)
```

**Step 1: Identify nodes** (group sequential statements):
- Node 1: statement 1 (read)
- Node 2: decision A > B (if)
- Node 3: max := A
- Node 4: max := B
- Node 5: decision max < C (if)
- Node 6: max := C
- Node 7: print(max)

**Step 2: Draw edges**:
- 1 → 2
- 2 → 3 (A > B true)
- 2 → 4 (A > B false)
- 3 → 5
- 4 → 5
- 5 → 6 (max < C true)
- 5 → 7 (max < C false)
- 6 → 7

Total edges E = 8, Total nodes N = 7

**Formula 1**:
> V(G) = E − N + 2 = 8 − 7 + 2 = **3**

**Formula 3** (predicate nodes):
- Predicate node at 2 (A > B): 1
- Predicate node at 5 (max < C): 1
- P = 2
> V(G) = P + 1 = 2 + 1 = **3** ✓

**Formula 2** (regions): Draw the graph and count 2 enclosed regions + 1 outer region = **3** ✓

---

### Interpretation of Cyclomatic Complexity

| V(G) | Interpretation |
|---|---|
| 1–10 | Simple program; low risk |
| 11–20 | Moderate complexity |
| 21–50 | High complexity; difficult to test and maintain |
| > 50 | Very high risk; consider redesign |

**V(G) also tells you**: The minimum number of test cases required for basis path testing (100% branch + statement coverage).

---

### Edge Case: Single Path Program

A program with no decisions (straight-line code):
- P = 0 → V(G) = 0 + 1 = **1**
- E = N − 1 → V(G) = (N−1) − N + 2 = **1** ✓
- 1 region (just the outer region) → **1** ✓

---

## 3.5 Basis Path Testing — Full Walkthrough

**Basis path testing** — a white-box technique that uses the cyclomatic complexity to determine the number of linearly independent paths (the **basis set**) and then designs test cases to cover each path.

**Guarantee**: Executing all basis paths achieves 100% statement coverage and 100% branch coverage.

### Procedure

1. Draw the control flow graph.
2. Compute V(G) — this is the number of basis paths to find.
3. Identify a **baseline path** (typically the "normal" execution path through the program).
4. Identify remaining basis paths by changing ONE decision outcome at a time from the baseline.
5. Design a test case for each path that forces execution along that specific path.

### Rule for Basis Paths

- In a simple program path (used for basis paths), **while loop bodies are executed at most once** and **repeat-until loop bodies are executed at most twice**.
- Each basis path must be distinct (introduces at least one new edge not in other paths).

---

### Worked Example: Basis Path Testing

Consider a program to find the maximum of three numbers. Using the CFG from Section 3.4 where V(G) = 3, we need 3 basis paths.

**CFG edges** (restated):
```
1→2, 2→3, 2→4, 3→5, 4→5, 5→6, 5→7, 6→7
```

**Baseline path (Path 1)**: Execute True branches:
- Path 1: 1 → 2 → 3 → 5 → 6 → 7
- Test case: A=10, B=5, C=20 → A > B (true, take node 3), max=10, max < C=20 (true, take node 6), max=20 ✓

**Path 2**: Flip first decision:
- Path 2: 1 → 2 → 4 → 5 → 6 → 7
- Test case: A=3, B=8, C=15 → A > B (false, take node 4), max=8, max < C=15 (true, take node 6), max=15 ✓

**Path 3**: Flip second decision:
- Path 3: 1 → 2 → 3 → 5 → 7
- Test case: A=10, B=5, C=3 → A > B (true, take node 3), max=10, max < C=3 (false, take node 7), max=10 ✓

Check: 3 paths total = V(G) = 3 ✓. All branches covered ✓.

---

## 3.6 Loop Coverage

**Loop coverage** requires the loop body be executed a specific set of number of times to catch different classes of bugs:

| Iterations | Rationale |
|---|---|
| 0 times | Is some action needed in the body that must also happen when body is skipped? |
| 1 time | Check lower bound; check initialization |
| 2 times | Check loop re-initialization |
| t times (typical) | Check behavior for typical iterations |
| max times | Check upper valid bound |
| max + 1 times | If maximum can be exceeded, what behavior results? |

---

## 3.7 Data-Flow Testing: Definitions, Uses, DU-Pairs

**Data-flow testing** focuses on paths along which variables are defined and then used. Motivation: errors often occur when a variable is defined but never used, or used before being defined.

### Variable Definition

A variable is **defined** (written to) when it appears:
- On the **left-hand side** of an assignment: `x = 17`, `x = y + 1`
- In an **input statement**: `read(x)`, `input(x)`
- As a **call-by-reference parameter**: `update(&x, y)`

### Variable Use

A variable is **used** (read from) when it appears:
- On the **right-hand side** of an assignment: `y = x + 17`
- As a **call-by-value parameter**: `y = sqrt(x)`, `update(x, y)`
- In the **predicate of a branch statement**: `if (x > 0)`

### p-use vs. c-use

| Term | Full name | When |
|---|---|---|
| **p-use** | predicate-use | Variable used in a branch condition/predicate |
| **c-use** | computation-use | Any other use (assignment RHS, function call argument, output) |

**Example**:
```
if (x > 0) {
    print(y);
}
```
- x has a **p-use** (in the predicate `x > 0`).
- y has a **c-use** (in the print statement).

### Def-Clear Path

A path is **def-clear** with respect to variable v if variable v is not re-defined anywhere along that path.

**Example**: Path from node 1 (where x is defined) to node 5 (where x is used) is def-clear if x is not assigned new value at nodes 2, 3, or 4.

### DU-Pair (Definition-Use Pair)

A **DU-pair** (d, u) for variable v:
- d is a node where v is **defined**.
- u is a node (c-use) or edge (p-use) where v is **used**.
- There exists a def-clear path with respect to v from d to u.

**Important**: The existence of a DU-pair does NOT require that the path is feasible (reachable in practice). An **infeasible** DU-pair is one where no input can force execution of the def-clear path.

---

### Worked Example: Identifying DU-Pairs

Consider a simple program with nodes 1–5:

```
Node 1: read(A)          -- A is defined (input statement)
Node 2: if (A > 0)       -- A is used (p-use)
Node 3:   B := A + 1     -- A is used (c-use), B is defined
Node 4: else
         B := 0          -- B is defined
Node 5: print(B)         -- B is used (c-use)
```

**DU-pairs for variable A**:
- Definition of A: node 1
- Uses of A: node 2 (p-use), node 3 (c-use)
- DU-pair (1, 2): path 1→2 is def-clear for A ✓
- DU-pair (1, 3): path 1→2→3 is def-clear for A ✓

**DU-pairs for variable B**:
- Definitions of B: node 3, node 4
- Use of B: node 5 (c-use)
- DU-pair (3, 5): path 3→5 — def-clear? B not redefined between 3 and 5 ✓
- DU-pair (4, 5): path 4→5 — def-clear? B not redefined between 4 and 5 ✓

---

## 3.8 Data-Flow Coverage Criteria: All-Defs, All-Uses

### All-Defs Coverage

**All-Defs**: For every program variable v, at least one def-clear path from **every definition** of v to **at least one** use (c-use or p-use) of v must be covered.

**Simpler**: Every place a variable is defined, at least one use of that definition must be reached by the test.

### All-Uses Coverage

**All-Uses**: For every program variable v, at least one def-clear path from **every definition** of v to **every** c-use and **every** p-use of v must be covered.

**Simpler**: Every defined value must reach every place that value could be used.

All-Uses is **stronger** than All-Defs.

---

### Worked Example: Checking All-Defs and All-Uses

Using the lecture example. Program has 5 nodes:

```
Node 1: A = input()       -- A defined
Node 2: if A > 0           -- A p-use, branches to 3 or 5
Node 3:   B = A + 1        -- A c-use, B defined
Node 4:   C = B * 2        -- B c-use, C defined
Node 5: (join/exit)        -- (further uses not specified)
```

**DU-pairs for A**: (1, node 2 p-use), (1, node 3 c-use)
**DU-pairs for B**: (3, node 4 c-use)

**Test case: path <1, 2, 3, 4, 5>**

Does this achieve **All-Defs for A**?
- Definition of A at node 1.
- Path includes node 2 (p-use of A) ✓ and node 3 (c-use of A) ✓.
- At least one use reached → All-Defs for A: **YES**.

Does this achieve **All-Uses for A**?
- All uses of A: node 2 (p-use) ✓, node 3 (c-use) ✓.
- Both reached by path <1,2,3,4,5> → All-Uses for A: **YES** (for this specific setup).

**Key insight from lecture**: Suppose there is also a path <1,2,5> (A > 0 is false, skip to exit):
- This introduces a DU-pair (1, edge 2→5) — the p-use of A on the false branch.
- If test cases only cover <1,2,3,4,5>, that edge is not covered.
- All-Defs might be achieved but All-Uses might not be.

**From lecture exercise (3 test paths: <1,2,3,4,5>, <1,3,4,5>, <1,2,3,5>)**:
- Even with three test cases, if the du-pair (1, edge <3,5>) for variable A is not covered by any path, All-Uses is NOT achieved.
- Conclusion: All-Defs can be achieved by a test suite that does not achieve All-Uses.

---

## 3.9 Coverage Subsumption Hierarchy

From weakest to strongest (each level implies all levels below it):

```
All-Defs
  ↑ subsumed by
All-Uses
  ↑ subsumed by
All-DU-Paths (covers every def-clear path from each def to each use)
  ↑ subsumed by
Path Coverage
```

And for logic coverage:

```
Statement Coverage (weakest)
  ↑
Branch Coverage
  ↑
Condition Coverage
  ↑
Branch/Condition Coverage
  ↑
Compound Condition Coverage
  ↑
Path Coverage (strongest)
```

**All-Uses coverage subsumes Branch Coverage** (because branch predicates involve p-uses).

---

## 3.10 Exam Tips & Common Traps — White-Box Testing

- **Three V(G) formulas**: All give the same answer. If you get different answers, recount E, N, or P.
  - V(G) = E − N + 2
  - V(G) = P + 1
  - V(G) = number of regions (planar graph)
- **Off-by-one in nodes/edges**: Count carefully. A node for the exit point is often forgotten. An edge for each branch outcome (not just each decision) must be counted.
- **Basis paths = V(G)**: The number of basis paths equals the cyclomatic complexity. You need exactly V(G) paths in the basis set.
- **p-use vs. c-use**: p-use is in a condition/predicate (branch); c-use is everywhere else.
- **Def-clear path does not mean feasible path**: An infeasible DU-pair still exists formally but no test can cover it.
- **All-Defs ≠ All-Uses**: A test suite can satisfy All-Defs without satisfying All-Uses.
- **Branch coverage subsumes statement coverage** (assuming no dead code) — not the other way.
- **Compound condition coverage**: Need 2^n combinations for n conditions in one predicate. For n=3: 8 combinations.
- **Loop coverage**: Remember 0, 1, 2, t, max, max+1 — six cases total.
- **Basis path loops**: While loop body executed at most once; repeat-until body at most twice.

---

---

# 4. Software Project Management (SPM)

## 4.1 Step-Wise Project Planning Overview

The Step-Wise model provides a structured approach to software project planning:

| Step | Activity |
|---|---|
| Step 0 | Select project (feasibility study, cost-benefit analysis) |
| Step 1 | Identify project scope and objectives |
| Step 2 | Identify project infrastructure |
| Step 3 | Analyze project characteristics |
| Step 4 | Identify products and activities (WBS, activity networks, critical path) |
| Step 5 | Estimate efforts for activities |
| Step 6 | Identify risks |
| Step 7 | Allocate resources |
| Step 8 | Review plan |
| Step 9 | Execute plan |
| Step 10 | Lower-level planning (repeat steps for sub-activities) |

---

## 4.2 Cost-Benefit Analysis

**Cost-benefit analysis** compares expected costs of development and operation with the benefits of having the project.

### Types of Costs

| Type | Description |
|---|---|
| Development costs | Staff, hardware, software tools, training for development |
| Setup costs | Infrastructure setup (servers, licenses, facilities) |
| Operational costs | Ongoing running costs after deployment |

### Types of Benefits

| Type | Description |
|---|---|
| Direct benefits | Quantifiable financial gains |
| Assessable indirect benefits | Benefits that can be estimated (e.g., improved productivity) |
| Intangible benefits | Benefits that cannot be quantified (e.g., improved brand) |

---

### Net Profit

> **Net Profit = Total Income − Total Costs** (over the life of the project)

Simple but ignores time value of money.

---

### Payback Period

**Payback period** — the time taken to break even (recover the initial investment).

> **Payback Period = Initial Investment / Annual Net Cash Flow**

(For projects with uneven cash flows: cumulate cash flows year by year until they equal the investment.)

**Limitation**: Ignores overall profitability. A project that pays back quickly but has low long-term return may be chosen over a better long-term project.

**Example**:
- Initial investment: 100,000 THB
- Annual net cash inflow: 25,000 THB
- Payback period = 100,000 / 25,000 = **4 years**

---

### Return on Investment (ROI) / Accounting Rate of Return (ARR)

> **ROI = (Average Annual Profit / Total Investment) × 100%**

**Worked Example (from lecture)**:
- Total profit over 5 years = 50,000 THB
- Total investment = 100,000 THB

Step 1: Average Annual Profit = 50,000 / 5 = 10,000 THB

Step 2: ROI = (10,000 / 100,000) × 100 = **10%**

**Interpretation**: Higher ROI is better. Use for comparing projects.

---

### Net Present Value (NPV)

**NPV** (Net Present Value) — accounts for the time value of money. Future money is worth less than present money.

> **Present Value (PV) = Cash Flow in Year t × 1 / (1 + r)^t**

Where:
- **r** = discount rate (expressed as a decimal, e.g., 8% = 0.08)
- **t** = year number (0 = now, 1 = one year from now, etc.)

> **NPV = Sum of PV of all cash flows (income − costs)**

**Decision rule**:

| NPV | Decision |
|---|---|
| NPV > 0 | Project adds value → accept |
| NPV < 0 | Project destroys value → reject |
| NPV = 0 | Project breaks even → decision depends on strategy |

**Worked Example**:

Project with 8% discount rate (r = 0.08):

| Year | Cash Flow | Discount Factor = 1/(1.08)^t | Present Value |
|---|---|---|---|
| 0 | −100,000 | 1.000 | −100,000 |
| 1 | +30,000 | 1/1.08 = 0.926 | +27,780 |
| 2 | +40,000 | 1/1.08² = 0.857 | +34,280 |
| 3 | +50,000 | 1/1.08³ = 0.794 | +39,700 |

NPV = −100,000 + 27,780 + 34,280 + 39,700 = **+1,760 THB**

Since NPV > 0, the project should be **accepted**.

**Step-by-step discount factor calculation**:
- Year 1: 1 / (1.08)^1 = 1 / 1.08 = 0.9259
- Year 2: 1 / (1.08)^2 = 1 / 1.1664 = 0.8573
- Year 3: 1 / (1.08)^3 = 1 / 1.2597 = 0.7938

**Edge case**: If discount rate r = 0, PV = cash flow (no discounting). If t = 0, PV = cash flow (year 0 is always at face value).

---

## 4.3 Work Breakdown Structure (WBS)

**WBS** (Work Breakdown Structure) — a hierarchical decomposition of a project into phases, activities, and tasks.

```
Project
├── Phase 1
│   ├── Activity 1.0
│   │   ├── Task 1.1
│   │   ├── Task 1.2
│   │   └── Task 1.3
│   └── Activity 2.0
└── Phase 2
    └── ...
```

**Goal**: The project goal is accomplished when all tasks in the WBS are completed.

### Why Create a WBS?

- Plans out the process needed to accomplish the project.
- Helps design the project architecture.
- Forms the basis for time and effort estimation.

### Three WBS Approaches

| Approach | Description | Starting point |
|---|---|---|
| Activity-based | List all activities the project involves | Activities → sub-activities → tasks |
| Product-based | Based on deliverables/work products | Products → sub-products → tasks |
| Hybrid | Mix of above | Combination |

### Task (Work Package) Specification

Each task in a WBS (work package) should include:
- Task ID, Name, Description
- Person in charge
- Resources required
- Preconditions (predecessor tasks)
- Duration
- Work product to be produced and acceptance criteria
- Risks involved

---

## 4.4 Activity Networks & Critical Path Method (CPM)

### Activity Network (PERT Chart)

An **activity network** shows the sequence of activities and their dependencies. It is produced from the WBS.

**PERT Chart creation steps**:
1. Identify specific activities and milestones (from WBS).
2. Determine proper sequence of activities.
3. Construct a network diagram.
4. Estimate time required for each activity.
5. Determine the critical path.
6. Update as the project progresses.

### Critical Path

**Critical path** — the series of activities that determines the earliest possible completion date of the project.

- Any **delay** in a critical path activity **delays the entire project**.
- Activities NOT on the critical path have **slack** (float) — they can be delayed without delaying the project.

### Calculating the Critical Path

**Forward pass**: Calculate Earliest Start (ES) and Earliest Finish (EF) for each activity.
> EF = ES + Duration

**Backward pass**: Calculate Latest Start (LS) and Latest Finish (LF) for each activity.
> LS = LF − Duration

**Slack (Total Float)**:
> **Slack = LS − ES = LF − EF**

Activities with **Slack = 0** are on the critical path.

---

### Worked Example: Critical Path

From the lecture, four paths through a project:

| Path | Activities | Duration |
|---|---|---|
| Path 1 | A-D-H-J | 14 days |
| Path 2 | B-E-H-J | 16 days |
| Path 3 | B-F-J | 9 days |
| Path 4 | C-G-I-J | 14 days |

**Critical path** = Path 2 (B-E-H-J) with 16 days — the longest path.

**Project duration** = 16 days.

**Slack for Path 3** = 16 − 9 = 7 days. Activities B, F, J on path 3 (exclusive to this path) can be delayed up to 7 days.

**Exam tip**: The critical path is always the **longest** path through the network — not the most important tasks, and not the shortest path.

---

## 4.5 Project Estimation Overview

Estimation involves:

| Estimate | What it covers |
|---|---|
| Size estimation | Lines of code (LOC), function points (FP) |
| Effort estimation | Person-months or person-hours needed |
| Cost estimation | Money needed (effort × cost per person-month) |
| Duration estimation | Calendar time (accounts for parallelism) |
| Staffing estimation | Number of people needed |

These feed into **scheduling**.

---

## 4.6 PERT — Expected Time, Variance, Standard Deviation, Z-score

**PERT** (Program Evaluation and Review Technique) uses three time estimates for each activity to handle uncertainty.

### Three Time Estimates

| Estimate | Symbol | Meaning |
|---|---|---|
| Optimistic time | **a** (or O) | Shortest possible time if everything goes perfectly |
| Most likely time | **m** (or M) | Most realistic/probable duration |
| Pessimistic time | **b** (or P) | Longest time if everything goes wrong |

### PERT Expected Time (te)

> **te = (a + 4m + b) / 6**

The "4" gives heavy weight to the most likely estimate. This formula assumes a beta distribution.

**Worked Example**:
- Activity X: a = 2 days, m = 5 days, b = 14 days
- te = (2 + 4×5 + 14) / 6 = (2 + 20 + 14) / 6 = 36 / 6 = **6 days**

**Edge case**: If a = m = b (certainty), te = (a + 4a + a) / 6 = 6a/6 = a. The expected time equals the certain time.

---

### PERT Variance (σ²)

> **σ² = ((b − a) / 6)²**

**Worked Example** (continuing from above):
- σ² = ((14 − 2) / 6)² = (12/6)² = 2² = **4 days²**

**Key insight**: Variance measures uncertainty. If b = a (no uncertainty), σ² = 0.

---

### PERT Standard Deviation (σ)

> **σ = (b − a) / 6**

**Worked Example**:
- σ = (14 − 2) / 6 = 12 / 6 = **2 days**

---

### Project Path Expected Time and Variance

For a path through the network, the **path expected time** is the sum of activity expected times:
> **T_path = Σ te**

The **path variance** is the sum of activity variances:
> **σ²_path = Σ σ²_activity**

The **path standard deviation**:
> **σ_path = √(σ²_path)**

---

### Probability of Completing by a Deadline (Z-score)

To find the probability that a path is completed by time T_D (deadline):

> **Z = (T_D − T_path) / σ_path**

Then look up Z in a standard normal distribution table to get the probability.

**Worked Example**:

A project's critical path has:
- Expected time T_path = 30 days
- σ_path = 4 days
- Deadline T_D = 36 days

Step 1: Z = (36 − 30) / 4 = 6 / 4 = **1.5**

Step 2: Look up Z = 1.5 in normal distribution table → probability ≈ **0.9332** (93.32% chance of completing on time).

**Common Z-table values** (memorize these):

| Z | Probability |
|---|---|
| 0.0 | 0.5000 (50%) |
| 0.5 | 0.6915 (69.15%) |
| 1.0 | 0.8413 (84.13%) |
| 1.5 | 0.9332 (93.32%) |
| 2.0 | 0.9772 (97.72%) |
| 2.5 | 0.9938 (99.38%) |
| 3.0 | 0.9987 (99.87%) |

**Edge case**: If T_D = T_path (deadline = expected time), Z = 0 → 50% probability. There is always a 50-50 chance of meeting a deadline set at the expected time.

**Negative Z**: If T_D < T_path, Z is negative → probability < 50%. For Z = −1.5, probability = 1 − 0.9332 = 0.0668 (6.68%).

---

### Full PERT Worked Example

**Project: 3-activity critical path**

| Activity | a | m | b |
|---|---|---|---|
| Design | 3 | 6 | 15 |
| Code | 2 | 4 | 12 |
| Test | 1 | 3 | 5 |

**Step 1: Expected times**
- Design: te = (3 + 4×6 + 15)/6 = (3 + 24 + 15)/6 = 42/6 = **7 days**
- Code: te = (2 + 4×4 + 12)/6 = (2 + 16 + 12)/6 = 30/6 = **5 days**
- Test: te = (1 + 4×3 + 5)/6 = (1 + 12 + 5)/6 = 18/6 = **3 days**

**Step 2: Variances**
- Design: σ² = ((15−3)/6)² = (12/6)² = 2² = **4**
- Code: σ² = ((12−2)/6)² = (10/6)² = (1.667)² = **2.78**
- Test: σ² = ((5−1)/6)² = (4/6)² = (0.667)² = **0.44**

**Step 3: Path expected time and variance**
- T_path = 7 + 5 + 3 = **15 days**
- σ²_path = 4 + 2.78 + 0.44 = **7.22**
- σ_path = √7.22 = **2.687 days**

**Step 4: Probability of completing by day 18**
- Z = (18 − 15) / 2.687 = 3 / 2.687 = **1.117**
- Probability ≈ interpolating between Z=1.0 (84.13%) and Z=1.5 (93.32%):
  - 84.13% + (1.117−1.0)/(1.5−1.0) × (93.32%−84.13%)
  - = 84.13% + 0.234 × 9.19% = 84.13% + 2.15% ≈ **86.3%**

---

## 4.7 Function Points (FP) — UFP, VAF, AFP

**Function Point Analysis** — a method for measuring software size based on the functionality it provides to users, independent of programming language or technology.

### Step 1: Identify and Count Function Types

Five function types, each classified as Simple, Average, or Complex:

| Function Type | Description |
|---|---|
| **EI** — External Input | User input transactions that process data or control information |
| **EO** — External Output | Transactions that send data/reports to users |
| **EQ** — External Inquiry | Input-output transactions requiring no computation (pure retrieval) |
| **ILF** — Internal Logical File | User-identifiable groups of logically related data maintained within the system |
| **EIF** — External Interface File | Files maintained by other systems but referenced by this system |

### Unadjusted Function Point (UFP) Weights

| Function Type | Simple | Average | Complex |
|---|---|---|---|
| EI (External Input) | 3 | 4 | 6 |
| EO (External Output) | 4 | 5 | 7 |
| EQ (External Inquiry) | 3 | 4 | 6 |
| ILF (Internal Logical File) | 7 | 10 | 15 |
| EIF (External Interface File) | 5 | 7 | 10 |

**UFP = Sum of (Count × Weight) for all function types**

---

### Step 2: Calculate Value Adjustment Factor (VAF)

VAF accounts for 14 General System Characteristics (GSC), each scored 0–5:

| Score | Meaning |
|---|---|
| 0 | Not present / no influence |
| 1 | Incidental influence |
| 2 | Moderate influence |
| 3 | Average influence |
| 4 | Significant influence |
| 5 | Strong influence throughout |

**Total Degree of Influence (TDI)** = Sum of all 14 GSC scores (range: 0–70)

> **VAF = 0.65 + (0.01 × TDI)**

VAF ranges from 0.65 (TDI=0) to 1.35 (TDI=70).

The 14 General System Characteristics [supplementary — exact names may vary by source]:
1. Data communications
2. Distributed data processing
3. Performance
4. Heavily used configuration
5. Transaction rate
6. Online data entry
7. End-user efficiency
8. Online update
9. Complex processing
10. Reusability
11. Installation ease
12. Operational ease
13. Multiple sites
14. Facilitate change

---

### Step 3: Calculate Adjusted Function Points (AFP)

> **AFP = UFP × VAF**

---

### Full Function Point Worked Example

**System components**:
- 4 External Inputs (Simple)
- 2 External Inputs (Average)
- 3 External Outputs (Average)
- 1 External Output (Complex)
- 2 External Inquiries (Simple)
- 1 Internal Logical File (Average)
- 1 External Interface File (Simple)

**Step 1: UFP calculation**

| Type | Count | Complexity | Weight | Total |
|---|---|---|---|---|
| EI | 4 | Simple | 3 | 12 |
| EI | 2 | Average | 4 | 8 |
| EO | 3 | Average | 5 | 15 |
| EO | 1 | Complex | 7 | 7 |
| EQ | 2 | Simple | 3 | 6 |
| ILF | 1 | Average | 10 | 10 |
| EIF | 1 | Simple | 5 | 5 |
| **UFP** | | | | **63** |

**Step 2: VAF**
- Suppose TDI = 40 (all 14 GSCs summed = 40)
- VAF = 0.65 + (0.01 × 40) = 0.65 + 0.40 = **1.05**

**Step 3: AFP**
- AFP = UFP × VAF = 63 × 1.05 = **66.15 FP**

**Edge cases**:
- TDI = 0 → VAF = 0.65 → AFP = UFP × 0.65 (system is "stripped down")
- TDI = 70 → VAF = 1.35 → AFP = UFP × 1.35 (maximum complexity adjustment)

---

## 4.8 COCOMO — Basic and Intermediate

**COCOMO** (Constructive Cost Model) — an algorithmic estimation model developed by Barry Boehm. Estimates effort and duration from software size (typically in KLOC).

### COCOMO Basic Model

> **Effort (PM) = a × (KLOC)^b**

> **Duration (TDEV) = c × (Effort)^d**

> **Staffing = Effort / Duration**

Where PM = person-months, TDEV = time to develop in months, KLOC = thousands of lines of code delivered.

**Coefficients by project type** [supplementary — memorize these]:

| Project Type | Description | a | b | c | d |
|---|---|---|---|---|---|
| Organic | Small teams, familiar domain, relaxed requirements | 2.4 | 1.05 | 2.5 | 0.38 |
| Semi-detached | Medium teams, mixed experience | 3.0 | 1.12 | 2.5 | 0.35 |
| Embedded | Tight constraints, complex hardware/software | 3.6 | 1.20 | 2.5 | 0.32 |

---

### Basic COCOMO Worked Example

**Given**: Organic project, 32 KLOC.

**Step 1: Effort**
> PM = 2.4 × (32)^1.05

Compute (32)^1.05:
- 32^1 = 32
- 32^0.05 = e^(0.05 × ln32) = e^(0.05 × 3.466) = e^(0.1733) ≈ 1.189
- 32^1.05 = 32 × 1.189 ≈ 38.05

> PM = 2.4 × 38.05 = **91.3 person-months**

**Step 2: Duration**
> TDEV = 2.5 × (91.3)^0.38

Compute (91.3)^0.38:
- ln(91.3) = 4.514
- 0.38 × 4.514 = 1.715
- e^1.715 ≈ 5.56

> TDEV = 2.5 × 5.56 = **13.9 months**

**Step 3: Staffing**
> Staffing = 91.3 / 13.9 = **6.6 ≈ 7 people**

---

### COCOMO Intermediate Model

The intermediate model multiplies the basic effort by **Effort Adjustment Factors (EAF)**, also called cost drivers.

> **Effort_adjusted = Basic_Effort × EAF**

Where **EAF = product of all effort multipliers** (one per cost driver).

**Cost driver categories** [supplementary — slides likely have full table]:
- Product attributes (reliability, database size, complexity)
- Computer attributes (execution time constraint, storage constraint, virtual machine volatility, computer turnaround time)
- Personnel attributes (analyst capability, applications experience, programmer capability, virtual machine experience, programming language experience)
- Project attributes (use of software tools, application of software engineering methods, required development schedule)

Each cost driver has a rating (Very Low, Low, Nominal, High, Very High, Extra High) with a corresponding multiplier. Nominal = 1.0.

**Worked Example**:

Basic effort = 91.3 PM (from above).

| Cost Driver | Rating | Multiplier |
|---|---|---|
| Required reliability | High | 1.15 |
| Analyst capability | High | 0.86 |
| Programmer capability | Nominal | 1.00 |
| Software tools | High | 0.91 |

EAF = 1.15 × 0.86 × 1.00 × 0.91 = 1.15 × 0.86 = 0.989; 0.989 × 0.91 = **0.900**

> Effort_adjusted = 91.3 × 0.900 = **82.2 person-months**

**Edge case**: If all cost drivers are Nominal, EAF = 1.0, and intermediate = basic.

---

### COCOMO Detailed Model

The detailed model applies EAFs at phase level (not project level) and accounts for the development phase being estimated. [supplementary — lecture slides likely contain full phase-specific tables]

---

## 4.9 Earned Value Management (EVM)

**Earned Value Management** — a technique for measuring project performance by integrating scope, schedule, and cost.

### Core EVM Terms (memorize all)

| Term | Symbol | Also called | Meaning |
|---|---|---|---|
| Planned Value | **PV** | BCWS (Budgeted Cost of Work Scheduled) | What you planned to have done (in dollars/cost units) by now |
| Earned Value | **EV** | BCWP (Budgeted Cost of Work Performed) | Value of work actually completed, measured at the planned cost |
| Actual Cost | **AC** | ACWP (Actual Cost of Work Performed) | What you actually spent for the work done |
| Budget at Completion | **BAC** | | Total planned budget for the entire project |

---

### EVM Performance Metrics

#### Cost Variance (CV)

> **CV = EV − AC**

- CV > 0: **Under budget** (good)
- CV < 0: **Over budget** (bad)
- CV = 0: Exactly on budget

**Memory aid**: CV = Earned − Actual. If you earned more than you spent, you're under budget.

#### Schedule Variance (SV)

> **SV = EV − PV**

- SV > 0: **Ahead of schedule** (good)
- SV < 0: **Behind schedule** (bad)
- SV = 0: Exactly on schedule

**Memory aid**: SV = Earned − Planned. If you've done more than you planned, you're ahead.

#### Cost Performance Index (CPI)

> **CPI = EV / AC**

- CPI > 1: Getting **more** value per dollar spent (efficient)
- CPI < 1: Getting **less** value per dollar spent (inefficient)
- CPI = 1: Exactly as efficient as planned

**Interpretation**: CPI = 0.8 means for every $1 spent, only $0.80 of planned work is being done.

#### Schedule Performance Index (SPI)

> **SPI = EV / PV**

- SPI > 1: Ahead of schedule
- SPI < 1: Behind schedule
- SPI = 1: Exactly on schedule

**Interpretation**: SPI = 0.75 means only 75% of planned work has been completed so far.

---

### EVM Forecasting Metrics

#### Estimate at Completion (EAC) — three variants

**Variant 1**: Assume future work proceeds at the current CPI:
> **EAC = BAC / CPI**

**Variant 2**: Assume remaining work proceeds at planned rate (only past overrun is fixed):
> **EAC = AC + (BAC − EV)**

**Variant 3**: Account for both cost and schedule performance:
> **EAC = AC + (BAC − EV) / (CPI × SPI)**

In exams, unless specified, use Variant 1 (EAC = BAC / CPI) as the default.

---

#### Estimate to Complete (ETC)

> **ETC = EAC − AC**

How much more will be spent from now to completion.

---

#### Variance at Completion (VAC)

> **VAC = BAC − EAC**

- VAC > 0: Projected to finish **under budget**
- VAC < 0: Projected to finish **over budget**

---

### Full EVM Worked Example

**Project data**:
- BAC = 200,000 THB (total budget)
- At end of Month 6 (midpoint):
  - PV = 120,000 THB (planned to have completed 120K worth by now)
  - EV = 100,000 THB (actually completed 100K worth of work)
  - AC = 110,000 THB (actually spent 110K so far)

**Step 1: Variances**

CV = EV − AC = 100,000 − 110,000 = **−10,000 THB** (over budget by 10K)

SV = EV − PV = 100,000 − 120,000 = **−20,000 THB** (behind schedule by 20K worth)

**Step 2: Indexes**

CPI = EV / AC = 100,000 / 110,000 = **0.909** (getting only 91 cents of value per dollar spent)

SPI = EV / PV = 100,000 / 120,000 = **0.833** (83.3% of planned work done)

**Step 3: Forecasting**

EAC (Variant 1) = BAC / CPI = 200,000 / 0.909 = **220,020 THB** (projected final cost)

ETC = EAC − AC = 220,020 − 110,000 = **110,020 THB** (still needs to spend)

VAC = BAC − EAC = 200,000 − 220,020 = **−20,020 THB** (projected overrun of ~20K)

**Summary**: Project is both over budget and behind schedule. At current performance, it will finish ~10% over budget.

---

### EVM Edge Cases

- **CPI = 1 and SPI = 1**: Project is perfectly on track. EAC = BAC, VAC = 0.
- **EV = 0**: Nothing has been completed. CPI = 0/AC = 0 (or undefined if AC = 0). SPI = 0/PV = 0.
- **EV = PV but AC > PV**: On schedule but over budget. CV < 0, SV = 0.
- **EV > PV and EV < AC**: Ahead of schedule but over budget.

---

## 4.10 Risk Management

### Risk Management Process

1. **Identify** — identify project, product, and business risks.
2. **Analyze** — assess the likelihood and consequences of each risk.
3. **Plan** — draw up plans to avoid or minimize effects.
4. **Monitor** — continuously monitor and control risks throughout the project.

### Risk Categories

| Category | Examples |
|---|---|
| Technology risks | Database cannot handle required transaction rate; reused components have defects |
| People risks | Cannot recruit staff with required skills; key staff ill at critical times |
| Organisational risks | Restructuring; financial problems causing budget cuts |
| Requirements risks | Major design rework needed due to requirements changes |
| Estimation risks | Time, defect repair rate, or size underestimated |
| Tools risks | CASE tool code is inefficient; tools cannot be integrated |

### Risk Exposure (Risk Score)

> **Risk Exposure = Risk Likelihood × Risk Impact**

Both likelihood and impact are scored on a scale of 1–10 (1 = low, 10 = high).

**Worked Example** (from lecture):

| Risk | Likelihood (1–10) | Impact (1–10) | Risk Exposure |
|---|---|---|---|
| R1: Requirements changes during coding | 1 | 8 | 1 × 8 = **8** |
| R2: Specification takes longer than expected | 3 | 7 | 3 × 7 = **21** |
| R3: Key staff sickness affects critical path | 5 | 7 | 5 × 7 = **35** |
| R4: Key staff sickness affects non-critical activities | 10 | 3 | 10 × 3 = **30** |
| R5: Module coding takes longer than expected | 4 | 5 | 4 × 5 = **20** |
| R6: Module testing reveals design errors | 1 | 10 | 1 × 10 = **10** |

**Priority order** (highest exposure first): R3 (35), R4 (30), R2 (21), R5 (20), R6 (10), R1 (8).

**Risk management strategy types**:

| Strategy | Description |
|---|---|
| Avoidance | Reduce the probability of the risk occurring |
| Minimization | Reduce the impact if the risk occurs |
| Contingency plan | Pre-plan what to do if the risk does occur |

### Risk Monitoring

- Assess each identified risk regularly: is it becoming more or less probable?
- Are the effects changing?
- Each key risk discussed at management progress meetings.

### Risk Indicators

| Risk Type | Potential Indicators |
|---|---|
| Technology | Late delivery of hardware/software; many reported technology problems |
| People | Poor staff morale; poor team relationships; job market changes |
| Organisational | Organizational gossip; lack of action by senior management |
| Tools | Reluctance to use tools; complaints about CASE tools |
| Requirements | Many change requests; customer complaints |
| Estimation | Failure to meet schedule; failure to clear reported defects |

---

## 4.11 Resource Scheduling & Constraints

### Project Types by Constraint

| Type | Definition | Strategy |
|---|---|---|
| **Time-constrained** | Must finish by an imposed date; resources can be added | Resource smoothing — minimize resource waste within deadline |
| **Resource-constrained** | Resource levels cannot be exceeded; delays acceptable | Minimize delay subject to resource limit |

### Resource Smoothing (Time-Constrained Projects)

**Resource leveling** — delay non-critical activities (using slack) to smooth out peak resource demand. Goals:
- Reduce peak demand.
- Reduce overall resources over project life.
- Minimize fluctuations in resource demand.

### Parallel Method (Resource-Constrained Projects)

Heuristic priority rules when resources are insufficient (applied iteratively from project start):
1. **Minimum slack** — prioritize activities with least slack (most critical).
2. **Smallest duration** — prefer shorter activities.
3. **Lowest activity ID** — tiebreaker.

When a resource conflict occurs, delay the lower-priority activity.

---

## 4.12 Exam Tips & Common Traps — SPM

### Cost-Benefit Analysis

- **NPV calculation**: Year 0 cash flow is NOT discounted (discount factor = 1). Costs are negative, revenues positive.
- **Payback period**: Simple cumulative sum — add cash flows year by year until you reach zero cumulative. If the question gives annual cash flows, payback = when cumulative = initial investment.
- **ROI formula**: (Average Annual Profit / Total Investment) × 100. Average annual profit = total net profit / years.
- **Higher discount rate → lower NPV**: More aggressive discounting makes future cash flows less valuable.

### PERT

- **te = (a + 4m + b) / 6**: The factor of 4 on m (most likely) is key. Do not use (a + m + b)/3.
- **σ = (b − a) / 6** (not divided by 3 or anything else).
- **σ² = σ²** — the variance is the square of the standard deviation.
- **Path variance = sum of variances** (not sum of standard deviations — do not add σ values directly).
- **Z interpretation**: Z > 0 means deadline is after expected time (probability > 50%). Z < 0 means deadline is before expected time (probability < 50%).
- **Probability is from normal table**: Z = 1.0 → 84.13%, NOT 68.27% (which is the range −1 to +1).

### Function Points

- **UFP first, then multiply by VAF**: Do not apply VAF to individual components.
- **VAF range**: 0.65 to 1.35. If TDI = 35, VAF = 0.65 + 0.35 = 1.00 (neutral).
- **Weight table**: ILF and EIF have higher weights than EI, EO, EQ. ILF Simple=7 is the smallest "file" weight; EIF Simple=5.
- **AFP can be greater or less than UFP**: If TDI > 35, VAF > 1.0 and AFP > UFP. If TDI < 35, AFP < UFP.

### COCOMO

- **Exponent b > 1**: Effort grows faster than linearly with size (diseconomies of scale). Embedded (b=1.20) is more super-linear than organic (b=1.05).
- **If EAF = 1.0**: Intermediate = Basic COCOMO.
- **Duration formula**: TDEV = 2.5 × (PM)^d. Note: c = 2.5 for all project types.
- **Staffing = Effort / Duration** (in consistent units, usually people).

### Earned Value Management

- **CV sign**: CV = EV − AC. Negative CV = over budget. Positive = under budget.
- **SV sign**: SV = EV − PV. Negative SV = behind schedule. Positive = ahead.
- **CPI < 1 is bad** (you are over budget); **SPI < 1 is bad** (you are behind schedule).
- **EAC = BAC / CPI** (default formula). If CPI < 1, EAC > BAC (over budget projection).
- **ETC = EAC − AC**: How much more to spend, NOT total remaining work in schedule terms.
- **VAC = BAC − EAC**: Negative VAC means projected overrun.
- **Units must match**: PV, EV, AC, BAC must all be in the same units (cost, not time).

### Critical Path

- **Longest path = critical path** (not shortest).
- **Slack = 0 on critical path** — any delay delays the project.
- **Multiple critical paths possible**: If two paths have the same longest duration, both are critical.
- **Resource constraints can change the critical path**: After resource leveling, a non-critical path may become critical.

### Risk Exposure

- **Risk Exposure = Likelihood × Impact** (simple multiplication).
- **High likelihood + low impact** can give same exposure as **low likelihood + high impact** — both need attention but different strategies.
- **Avoidance vs. contingency**: Avoidance prevents the risk from occurring; contingency handles it if it does occur.

---

## Quick Reference: All Key Formulas

### SQA / Reliability

| Formula | Expression |
|---|---|
| MTTF | Total operating time / Number of failures |
| MTBF | MTTF + MTTR |
| Availability | MTBF / (MTBF + MTTR) |
| Reliability (lecture) | MTBF / (1 + MTBF) |
| Defect Density | Number of defects / Size (KLOC) |

### White-Box Testing

| Formula | Expression |
|---|---|
| Cyclomatic Complexity (1) | V(G) = E − N + 2 |
| Cyclomatic Complexity (2) | V(G) = P + 1 |
| Cyclomatic Complexity (3) | V(G) = number of regions |

### PERT

| Formula | Expression |
|---|---|
| Expected time | te = (a + 4m + b) / 6 |
| Variance | σ² = ((b − a) / 6)² |
| Standard deviation | σ = (b − a) / 6 |
| Path variance | σ²_path = Σ σ²_i |
| Z-score | Z = (T_D − T_path) / σ_path |

### Function Points

| Formula | Expression |
|---|---|
| VAF | VAF = 0.65 + (0.01 × TDI) |
| AFP | AFP = UFP × VAF |

### COCOMO

| Formula | Expression |
|---|---|
| Basic Effort | PM = a × (KLOC)^b |
| Basic Duration | TDEV = c × (PM)^d |
| Staffing | PM / TDEV |
| Intermediate Effort | PM_adjusted = PM_basic × EAF |

### Earned Value Management

| Formula | Expression |
|---|---|
| Cost Variance | CV = EV − AC |
| Schedule Variance | SV = EV − PV |
| CPI | EV / AC |
| SPI | EV / PV |
| EAC (default) | BAC / CPI |
| EAC (re-estimate remaining) | AC + (BAC − EV) |
| ETC | EAC − AC |
| VAC | BAC − EAC |

### Financial

| Formula | Expression |
|---|---|
| ROI | (Average Annual Profit / Total Investment) × 100% |
| PV of future cash flow | Cash Flow_t × 1/(1+r)^t |
| Risk Exposure | Likelihood × Impact |

---

*End of study guide.*
