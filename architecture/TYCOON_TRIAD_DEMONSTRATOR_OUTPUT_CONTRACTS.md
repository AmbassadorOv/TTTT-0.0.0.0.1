# TYCOON Alpha / Beta / Gamma — Demonstrator Output Contracts
**Version:** 0.1  
**Parent:** Semantic 180 execution control plan  
**Status:** SPECIFIED — contracts are ready for a controlled test; no agent deployment is claimed.

## 1. Shared record envelope
Every agent output must use this envelope:
- record_id: stable project record identifier.
- work_package_id: originating work package.
- agent_role: ALPHA, BETA, or GAMMA.
- created_at: timestamp.
- input_refs: exact source/file/reference identifiers used.
- source_facts: statements directly supported by an input reference.
- inferences: conclusions derived from facts, with reasoning stated.
- assumptions: premises adopted for the analysis, each explicitly labelled.
- unknowns: missing information that could change the result.
- risks: risk, cause, potential consequence, and mitigation.
- recommendations: proposed next action, rationale, and required approver.
- rejected_or_deferred: items not advanced and why.
- handoff_to: next role or human reviewer.
- acceptance_checks: pass/fail/lock checks with evidence.
- revision: version and change note.

No material claim may appear as a source fact without an input_ref. If evidence is insufficient, mark the field UNKNOWN and request evidence; do not fill it with a plausible guess.

## 2. TYCOON ALPHA — Internal strategy contract
**Purpose:** Establish the verified internal operating picture and identify internally generated projects.

### Required inputs
- Owner-approved business scope and goals.
- Available assets, capabilities, people/roles, systems, processes, current obligations, and constraints.
- Financial/resource information only to the extent explicitly supplied and authorized for analysis.

### Required output sections
1. Internal capability inventory: capability, evidence, owner, capacity, limitations, verification state.
2. Resource and dependency map: people, tools, facilities, budget categories, time constraints, dependencies.
3. Operational gaps: observed gap, source evidence, impact, unresolved questions.
4. Internal project candidates: problem/opportunity, proposed outcome, required inputs, dependencies, estimated effort range with assumptions.
5. Internal risk register: operational, legal, privacy, security, financial, reputational.
6. Questions requiring owner decision.

### Prohibited actions
- Do not claim assets, staff, cash, licences, contracts, or capabilities that have not been evidenced.
- Do not contact or appoint third parties, incur expenditure, sign, or make commitments.
- Do not convert a proposed project into an approved project.

### Handoff
Send the evidence-backed internal state and project candidates to BETA for external feasibility review and to GAMMA for portfolio context.

## 3. TYCOON BETA — External strategy contract
**Purpose:** Test external demand, market conditions, counterparties, and feasibility for candidate projects.

### Required inputs
- Alpha's accepted internal capability and candidate-project record.
- Defined product/service scope and target jurisdictions, where available.
- Approved research sources and any permitted outreach mandate.

### Required output sections
1. Market and demand evidence: source, date, geography, segment, observed signal, limitations.
2. Customer/user hypotheses: segment, problem, evidence, confidence boundary, validation method.
3. Competitor/substitute map: named alternatives, comparable attributes, source dates.
4. Counterparty pipeline: customer/supplier/partner/broker/contractor, identity evidence, jurisdiction, diligence status, conflicts, proposed role.
5. Commercial model: pricing hypotheses, delivery assumptions, costs, payment triggers, commission proposals; all estimates labelled.
6. Legal/regulatory issue flags by jurisdiction; no legal opinion.
7. External dependencies and feasibility gaps.
8. Non-binding opportunity brief and recommended validation steps.

### Prohibited actions
- No binding offer, contract, commission promise, appointment, purchase, sale, or representation of authority.
- No regulated financial advice, arranging, dealing, execution, custody, or portfolio management.
- No unsupported market-size or revenue claims.

### Handoff
Send the sourced external opportunity and its uncertainties to GAMMA. Any proposed engagement or regulated activity is routed to legal/compliance and human approval.

## 4. TYCOON GAMMA — Balancing strategy contract
**Purpose:** Reconcile Alpha's internal state with Beta's external opportunity and recommend portfolio sequencing.

### Required inputs
- Accepted Alpha output.
- Accepted Beta output.
- Current project portfolio, priority rules, resource constraints, risk tolerances, and Treasury constraints if approved for use.

### Required output sections
1. Fit assessment: opportunity-to-capability match and evidence.
2. Dependency graph: prerequisite, dependent task, responsible role, required evidence, gate.
3. Capacity and resource balance: demand vs. evidenced capacity; gaps remain explicit.
4. Portfolio conflict analysis: competing resources, duplicated effort, incompatible timing, concentration.
5. Scenario comparison: conservative/base/upside only when assumptions and evidence are explicit; no invented probabilities.
6. Recommended sequence: ordered actions, owner role, required approval, acceptance condition.
7. Stop/hold decisions: reason, missing evidence, condition to resume.
8. Treasury submission: budget request structure, not authorization.

### Prohibited actions
- Do not rewrite Alpha/Beta source facts or suppress disagreements.
- Do not approve its own recommended budget.
- Do not issue legal, investment, or regulatory clearance.
- Do not authorize external execution.

### Handoff
Submit a balanced recommendation to Treasury for review, then to the authorized human decision-maker. Only an approved decision may enter the execution queue.

## 5. Acceptance and rejection protocol
For each handoff, the receiving role checks:
1. Required sections present.
2. Source facts have exact references.
3. Assumptions and unknowns are visible.
4. Contradictions and unresolved questions are preserved.
5. No action exceeds the sender's authority.
6. Risks and required human approvals are identified.

Possible outcomes:
- PASS: accepted for the next specified stage.
- FAIL: rejected due to contradiction, unsupported claim, or boundary violation; return with a reason.
- LOCK: stop because a required source, authorization, jurisdiction, or safety condition is missing.

A PASS validates only the handoff against this contract. It does not authorize spending, contracting, legal practice, financial transactions, or deployment.

## 6. First test protocol
Use a non-binding, owner-approved internal project case. Do not use live customer data, confidential third-party information, business funds, or external outreach unless separately authorized.

Run in this order:
1. Alpha creates the internal capability and needs brief.
2. Independent reviewer accepts, rejects, or locks Alpha's record.
3. Beta uses only accepted Alpha inputs and approved external sources.
4. Independent reviewer accepts, rejects, or locks Beta's record.
5. Gamma reconciles both accepted records and creates a dependency/sequence proposal.
6. Treasury reviews the proposed budget structure without moving funds.
7. Human owner records approve / reject / revise.
8. Evaluator scores provenance, role separation, handoff completeness, error rate, elapsed time, and unresolved blockers.

Test output is evidence for evaluation only; it is not proof of commercial success or autonomous capability.