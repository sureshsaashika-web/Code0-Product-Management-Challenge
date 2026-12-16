# Product Requirements Document (PRD)

## Evidence-Backed Findings

**Product:** Code0  
**Platform:** Visual Studio Code Extension  
**Feature:** Evidence-Backed Findings  
**Document Status:** Proposed  
**Version:** 1.0  
**Priority:** High  
**Prepared:** December 2026

---

## 1. Product Overview

### 1.1 Product Background

Code0 is a VS Code extension designed to help developers understand and work with unfamiliar codebases through AI-assisted code exploration.

When developers investigate an existing project, they often need to understand function behaviour, trace dependencies, identify relevant files and interpret complex execution paths.

AI-assisted explanations can reduce this investigation effort. However, developers still need a reliable way to verify whether the explanations accurately reflect the source code.

### 1.2 Proposed Feature

Evidence-Backed Findings is a proposed Code0 feature that connects important technical claims in an AI-generated answer to the source code supporting them.

For each relevant claim, the feature provides:

- A source file and line reference.
- An indication of whether the claim is directly supported or inferred.
- A brief explanation of the evidence.
- A warning when available source code does not adequately support the claim.
- An indication when a referenced source has changed.

The feature aims to make Code0 answers easier to inspect and verify.

It does not guarantee that an answer is correct or replace developer judgement, code review or runtime testing.

### 1.3 Product Vision

Help developers move from simply receiving AI-generated code explanations to understanding the evidence behind those explanations.

### 1.4 Product Goals

1. Improve transparency in AI-generated technical explanations.
2. Reduce the effort required to verify important code-related claims.
3. Distinguish directly supported statements from interpretations.
4. Identify claims that require further investigation or runtime testing.
5. Improve developer confidence without creating misleading certainty.

---

## 2. Problem Definition

### 2.1 Core Problem

AI-generated code explanations can contain technically plausible statements that are difficult for developers to verify quickly.

A developer may receive an explanation about a function's behaviour, error handling or dependencies without knowing exactly which source lines support the statement.

This creates a verification gap between what the AI explains and what the developer can independently confirm.

### 2.2 Problem Observed During Evaluation

During the evaluation of Code0 using the Excalidraw repository, several investigations required manual source verification.

One example involved the image retrieval workflow.

The investigation found that `FileManager.getFiles()` performs retrieval inside a `try` block and clears fetching markers in a `finally` block.

However, if the underlying retrieval operation rejects, the normal loading and error-status updates may be skipped.

This observation required examining the actual implementation rather than relying only on the explanation.

It also demonstrated an important distinction:

- What the source code directly shows.
- What can reasonably be inferred from the source.
- What still requires runtime verification.

### 2.3 Current User Challenges

| Challenge | Developer Impact |
|---|---|
| Claims lack precise source references. | Developers must search manually for supporting code. |
| Direct observations and interpretations are mixed. | Developers may mistake an inference for a confirmed fact. |
| Runtime behaviour is difficult to establish through static code alone. | Developers may accept conclusions that require further testing. |
| Unsupported claims are difficult to identify. | Developers spend additional time checking explanations. |
| Source files may change after an answer is generated. | Previously valid references may become outdated. |

### 2.4 Problem Statement

Developers using AI-assisted code exploration need a transparent way to inspect the source evidence behind important technical claims.

Without claim-level evidence and clear distinctions between observations, interpretations and unresolved questions, developers must independently reconstruct the reasoning behind an answer.

Evidence-Backed Findings aims to reduce this verification effort while communicating the limitations of source-based analysis.

---

## 3. Product Objectives and Success Criteria

### 3.1 Primary Objectives

| ID | Objective | Expected Outcome |
|---|---|---|
| OBJ-01 | Provide source references for important technical claims. | Developers can navigate directly to relevant code. |
| OBJ-02 | Classify the evidence supporting each claim. | Developers can distinguish observations from interpretations. |
| OBJ-03 | Identify unsupported claims. | Developers know which statements require further investigation. |
| OBJ-04 | Detect outdated source references. | Developers are not presented with stale evidence as current. |
| OBJ-05 | Reduce manual verification effort. | Developers spend less time locating supporting code. |

### 3.2 Proposed Success Criteria

The following targets are initial product hypotheses and must be validated through testing.

| Metric | Proposed Target |
|---|---|
| Accuracy of source references | At least 95% |
| Claims incorrectly labelled as directly supported | No more than 5% |
| Coverage of eligible technical claims | At least 90% |
| Detection of unsupported claims | At least 90% |
| Reduction in claim verification time | At least 25% |
| Developer-reported improvement in answer transparency | At least 80% positive feedback |

### 3.3 Non-Goals

The feature will not attempt to:

- Guarantee the correctness of every AI-generated answer.
- Prove runtime behaviour using source code alone.
- Replace automated tests or manual code review.
- Discover every possible dependency in a repository.
- Provide numerical confidence scores without a validated methodology.
- Modify source code automatically.
- Replace existing debugging and development tools.

---

## 4. Target Users and User Personas

### 4.1 Primary Target Users

The primary users are developers who use AI-assisted tools to understand, investigate and navigate unfamiliar codebases.

The feature is particularly relevant to:

- Developers joining existing software projects.
- Developers investigating bugs or unexpected behaviour.
- Developers reviewing AI-generated technical explanations.
- Junior developers learning unfamiliar frameworks or repositories.

### 4.2 User Persona 1: Developer Exploring an Unfamiliar Codebase

**Profile:** Software developer working with an existing project for the first time.

**Goals:**
- Understand how unfamiliar functions work.
- Identify relevant files and dependencies.
- Reduce the time spent manually navigating source code.
- Verify AI-generated explanations quickly.

**Pain Points:**
- Large repositories make source navigation difficult.
- AI explanations may not identify their supporting code.
- Following complex execution paths requires repeated investigation.

**Expected Feature Value:**

Evidence-Backed Findings allows the developer to inspect the source behind important claims without manually reconstructing the entire investigation.

### 4.3 User Persona 2: Developer Debugging Existing Functionality

**Profile:** Developer investigating unexpected behaviour in an existing application.

**Goals:**
- Understand relevant control flow.
- Identify possible error-handling issues.
- Distinguish source-supported observations from runtime assumptions.
- Locate code that requires further testing.

**Pain Points:**
- AI-generated explanations may overlook important conditions.
- Source code alone cannot establish every runtime outcome.
- Unsupported conclusions can lead to incorrect debugging decisions.

**Expected Feature Value:**

The feature highlights the evidence behind an explanation and identifies conclusions that require additional verification.

### 4.4 User Persona 3: Junior Developer or Student

**Profile:** Learner developing practical programming skills by exploring real-world repositories.

**Goals:**
- Understand unfamiliar code.
- Learn how functions and modules interact.
- Follow explanations back to their original source.
- Develop the habit of verifying technical information.

**Pain Points:**
- Difficult-to-understand code structures.
- Limited experience evaluating AI-generated explanations.
- Difficulty distinguishing facts from assumptions.

**Expected Feature Value:**

The feature provides a transparent connection between explanations and source code, encouraging independent verification.

---

## 5. User Stories

| ID | User Story | Expected Benefit | Priority |
|---|---|---|---|
| US-01 | As a developer, I want important technical claims to include source references. | I can locate the relevant implementation quickly. | Must |
| US-02 | As a developer, I want to know whether a claim is directly supported or inferred. | I can evaluate the strength of the explanation. | Must |
| US-03 | As a developer, I want to open the referenced source location. | I can independently inspect the code. | Must |
| US-04 | As a developer, I want unsupported claims to be identified. | I know which statements require further investigation. | Must |
| US-05 | As a developer, I want explanations involving runtime behaviour to be flagged when source analysis is insufficient. | I avoid treating static analysis as runtime proof. | Must |
| US-06 | As a developer, I want to know when referenced code has changed. | I can identify outdated evidence. | Should |
| US-07 | As a developer, I want to expand evidence details when necessary. | I can understand why a source supports a particular claim. | Should |
| US-08 | As a developer, I want answers to remain readable even when evidence validation is unavailable. | I can continue my investigation without unnecessary interruption. | Must |

## 6. User Needs and Product Response

| User Need | Proposed Product Response |
|---|---|
| Understand where an answer comes from. | Attach source references to relevant claims. |
| Verify a technical statement. | Provide file paths, line ranges and source previews. |
| Distinguish facts from interpretations. | Display evidence classifications. |
| Identify uncertain conclusions. | Flag claims requiring further investigation. |
| Avoid stale references. | Detect and communicate source changes. |
| Understand why a claim received a particular label. | Provide an expandable evidence explanation. |
| Continue working when validation fails. | Preserve the original answer and show validation limitations. |

## 7. User Story Prioritisation

### Must Have

These capabilities are essential to the feature's core value:

- Claim-level source attribution.
- Evidence classification.
- Source navigation.
- Unsupported-claim identification.
- Clear indication when a claim requires runtime verification.
- Readable fallback when evidence validation is unavailable.

### Should Have

These capabilities improve usability and reliability:

- Expandable evidence explanations.
- Source freshness indicators.
- Consolidated source references.
- Clear indication of partially supported claims.

### Could Have

Potential enhancements for future releases:

- Filtering claims by evidence type.
- Exporting answers with their supporting references.
- Comparing evidence across different repository revisions.

These enhancements should be considered only after validating the core experience.

---

## 8. Feature Workflow

### 8.1 Overview

Evidence-Backed Findings operates after Code0 generates an answer.

The proposed workflow consists of five stages:

1. Answer generation.
2. Technical claim identification.
3. Source reference retrieval.
4. Evidence validation.
5. Evidence presentation.

### 8.2 Detailed Workflow

**Stage 1: Answer Generation**

The developer submits a question about the codebase.

Code0 generates an answer using its existing AI provider and available repository context.

**Stage 2: Claim Identification**

The system identifies important technical claims that require source attribution.

Examples include:

- Function behaviour.
- Control-flow descriptions.
- Data persistence operations.
- Error-handling behaviour.
- Function definitions and call relationships.

General programming advice, conversational text and broad summaries do not necessarily require claim-level evidence.

**Stage 3: Source Reference Retrieval**

For each eligible claim, the system identifies potential supporting source references.

Each reference should contain:

- Repository identity.
- File path.
- Relevant line range.
- Repository revision or equivalent source version.
- Source content required for verification.

A reference must not be treated as evidence merely because a file or function name matches the claim.

**Stage 4: Evidence Validation**

The system performs two separate checks.

**A. Reference Integrity Check**

Determines whether:

- The referenced file exists.
- The referenced line range is valid.
- The referenced content matches the recorded source revision.
- The relevant source was actually available to the answer-generation process.

**B. Claim Support Check**

Determines whether the referenced source adequately supports the technical claim.

Possible results:

| Validation Result | Meaning |
|---|---|
| Supported | The available source sufficiently supports the claim. |
| Partially Supported | The source supports only part of the claim. |
| Not Supported | The source does not adequately support the claim. |
| Unable to Determine | The available evidence is insufficient for a reliable decision. |

The support check must not be treated as infallible. It is an additional verification step, not proof of correctness.

**Stage 5: Evidence Presentation**

The system attaches the appropriate evidence label and source reference to each eligible claim.

The original answer remains readable even when validation is incomplete or unavailable.

---

## 9. Evidence Classification

Every eligible technical claim should receive one of the following labels.

| Label | Meaning | User Interpretation |
|---|---|---|
| Seen in Code | Available source directly supports the claim. | The cited code visibly establishes the statement. |
| Interpretation | The claim is inferred from one or more source locations. | The conclusion requires reasoning beyond a single direct observation. |
| Needs Runtime Check | The claim depends on behaviour that source inspection alone cannot establish. | Further execution or testing is required. |
| No Source Found | No adequate supporting source was identified. | The claim needs independent investigation. |

### 9.1 Seen in Code

Used when the referenced source directly demonstrates the claim and both validation checks succeed.

Example:

Claim: "`LocalData.save()` schedules the save operation."

The relevant implementation directly shows the scheduling behaviour.

### 9.2 Interpretation

Used when the conclusion is derived by combining multiple source locations or interpreting their relationships.

Example:

Claim: "The local-save workflow coordinates scene persistence and image-file storage."

This requires examining multiple parts of the implementation.

### 9.3 Needs Runtime Check

Used when the claim concerns behaviour that cannot be established through static source inspection alone.

Example:

Claim: "A failed storage operation always results in a visible warning to the user."

The source may show the warning mechanism, but whether a particular failure reaches that mechanism can depend on runtime conditions.

### 9.4 No Source Found

Used when the system cannot identify sufficient supporting source code.

The interface should explain what evidence was missing and, where possible, suggest which area needs investigation.

### 9.5 Important Classification Rules

- A citation alone does not establish that a claim is supported.
- A claim must not receive Seen in Code if either validation check fails.
- Partially supported claims must be narrowed or classified more cautiously.
- Absence claims must include the search scope and method.
- Runtime behaviour must not be presented as proven solely through static source analysis.
- The system must not assign numerical confidence scores without a validated methodology.

---

## 10. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Identify important technical claims in generated answers. | Must |
| FR-02 | Retrieve potential supporting source references for eligible claims. | Must |
| FR-03 | Display file paths and relevant line ranges. | Must |
| FR-04 | Classify claims using the four evidence labels. | Must |
| FR-05 | Validate source-reference integrity separately from claim support. | Must |
| FR-06 | Identify unsupported and partially supported claims. | Must |
| FR-07 | Identify claims requiring runtime verification. | Must |
| FR-08 | Allow developers to open referenced source locations. | Must |
| FR-09 | Display an expandable explanation of the supporting evidence. | Should |
| FR-10 | Detect when referenced source has changed. | Should |
| FR-11 | Record the repository revision associated with evidence

## 14. Non-Functional Requirements

### 14.1 Performance

- Evidence validation must not unnecessarily delay the initial answer.
- The original answer should appear before optional evidence details are fully loaded.
- Source references should be retrieved efficiently.
- Repeated validation of unchanged source should be avoided where practical.
- Validation latency should be measured during prototyping before setting a release target.

### 14.2 Accuracy and Reliability

- Every source reference must correspond to an identifiable repository location.
- Source integrity and claim support must be validated separately.
- The system must not label a claim Seen in Code if either validation check fails.
- Unsupported or partially supported claims must be identified accurately.
- Validation failures must not cause the original answer to disappear.
- Evidence labels must not imply certainty beyond what the source establishes.

### 14.3 Usability

- Evidence indicators should be easy to understand.
- Source references should be accessible directly from the answer.
- Evidence details should be expandable to avoid clutter.
- The original answer should remain readable without opening every reference.
- Developers should be able to distinguish source observations from interpretations.

### 14.4 Accessibility

- Evidence labels must use descriptive text rather than colour alone.
- All interactive elements must support keyboard navigation.
- Source previews and evidence explanations should be accessible to screen readers.
- Icons must have meaningful accessible labels.

### 14.5 Privacy and Security

- Source code must be handled according to Code0's existing provider and workspace permissions.
- Evidence validation must not expose files excluded by workspace restrictions.
- The system should avoid storing unnecessary source-code content.
- Cached evidence must be associated with the correct repository and source revision.
## 18. Testing and Validation Strategy

The purpose of testing is to determine whether Evidence-Backed Findings improves developers' ability to verify Code0 answers without introducing misleading evidence or unnecessary delays.

### 18.1 Testing Objectives

The testing process should establish whether:

1. Source references point to the correct repository locations.
2. Referenced code genuinely supports the associated claims.
3. Evidence classifications accurately represent the strength of available evidence.
4. Developers can identify unsupported or runtime-dependent claims.
5. Evidence presentation reduces manual verification effort.
6. Validation does not significantly affect answer-generation performance.

### 18.2 Test Scenarios

| Test ID | Scenario | Expected Behaviour |
|---|---|---|
| T-01 | Direct function definition | Correct source location is displayed. |
| T-02 | Direct function call | The referenced code supports the stated relationship. |
| T-03 | Multi-file control flow | Relevant source locations are linked and the claim is classified appropriately. |
| T-04 | Inferred behaviour | The claim is labelled Interpretation. |
| T-05 | Runtime-dependent behaviour | The claim is labelled Needs Runtime Check. |
| T-06 | Unsupported technical claim | The system displays No Source Found. |
| T-07 | Missing source file | Invalid references are rejected. |
| T-08 | Modified source file | The reference is marked potentially outdated. |
| T-09 | Partial source support | The claim is narrowed or assigned a weaker classification. |
| T-10 | Repository search for absence | The search scope and limitations are disclosed. |
| T-11 | Validation service failure | The answer remains readable and validation status is communicated. |
| T-12 | Multiple source references | Each reference opens the correct location. |

### 18.3 Comparative User Testing

A controlled comparison should be conducted with developers performing the same repository-understanding tasks under two conditions:

**Baseline:** Developers use Code0's existing answer and manually verify its claims.

**Proposed experience:** Developers use Code0 with Evidence-Backed Findings.

Participants should complete equivalent tasks across both conditions. Task order should be varied where practical to reduce learning effects.

Measure:

- Time required to verify technical claims.
- Number of correctly identified unsupported claims.
- Accuracy of developers' understanding of source evidence.
- Number of unnecessary source-navigation actions.
- Developer confidence compared with actual verification accuracy.

The evaluation should include developers with different levels of repository familiarity.

### 18.4 Evaluation Dataset

The test dataset should contain manually reviewed technical claims from multiple repositories.

It should include:

- Directly observable code behaviour.
- Claims requiring multiple source files.
- Claims based on interpretation.
- Runtime-dependent behaviour.
- Unsupported claims.
- Claims affected by source modifications.

Each claim should have an independently reviewed expected classification and supporting source reference, where available.

The dataset should be maintained separately from the feature's implementation to reduce the risk of testing against only examples the system was designed to handle.

---

## 19. Success Metrics

The following are proposed release targets. They must be validated during prototyping and adjusted if the baseline demonstrates that they are unrealistic.

| Metric | Target | Measurement Method |
|---|---:|---|
| Source reference accuracy | ≥95% | Percentage of displayed references pointing to the correct source location. |
| False Seen in Code rate | ≤5% | Percentage of Seen in Code claims that are not adequately supported. |
| Eligible claim coverage | ≥90% | Percentage of eligible technical claims receiving an evidence classification. |
| Unsupported claim detection | ≥90% | Percentage of manually identified unsupported claims correctly flagged. |
| Verification time reduction | ≥25% | Comparison of median verification time against baseline Code0. |
| Evidence clarity | ≥80% positive feedback | Post-task developer survey. |
| Outdated reference detection | ≥95% | Percentage of tested modified references correctly identified as outdated. |

### 19.1 Primary Success Metric

The primary success metric is **source reference accuracy**.

A feature that produces many citations but frequently points to irrelevant or incorrect code would reduce trust rather than improve it.

Therefore, reference accuracy and false Seen in Code rate should be treated as release-blocking quality measures.

### 19.2 Secondary Success Metrics

Secondary measures include:

- Reduced time spent navigating source files.
- Improved developer understanding of evidence strength.
- Increased detection of unsupported technical claims.
- Positive feedback on answer transparency.
- Low validation-related interruption and failure rates.

### 19.3 Guardrail Metrics

The following guardrails should be monitored:

- Median and 95th-percentile validation latency.
- Frequency of incorrect evidence classifications.
- Frequency of missing or broken source references.
- Rate of users interpreting evidence labels as guarantees of correctness.
- Provider-specific validation failures.

The feature should not be considered successful if faster verification comes at the cost of increased false confidence.

---

## 20. Measurement and Monitoring Plan

### Before Implementation

- Establish the current Code0 verification-time baseline.
- Prepare a manually reviewed claim dataset.
- Define the classification guidelines.
- Identify available source-access and repository-revision information.
- Evaluate whether reference integrity can be checked reliably.

### During Prototype Testing

- Measure source reference accuracy.
- Measure claim-support validation accuracy.
- Record validation latency.
- Collect developer feedback.
- Identify failure patterns across different repositories.

### Before Release

- Run the complete test dataset.
- Conduct comparative user testing.
- Verify accessibility and source-navigation behaviour.
- Review false-positive and false-negative classifications.
- Confirm that the original answer remains available when validation fails.

### After Release

- Monitor validation failures and latency.
- Review reported incorrect references.
- Track changes in evidence accuracy across providers.
- Collect feedback on evidence usefulness and clarity.
- Reassess the classification system as new failure patterns emerge.

### Release Decision

The feature should proceed to a broader release only when:

1. Source reference accuracy meets the proposed target.
2. False Seen in Code classifications remain within the acceptable threshold.
3. Unsupported claim detection demonstrates reliable performance.
4. Validation does not create unacceptable delays.
5. Comparative testing shows measurable improvement in verification efficiency without increasing overconfidence.

If claim-support validation does not meet the required accuracy, Code0 should consider releasing verified source links without evidence-strength labels as an initial, lower-risk version.
## 21. Implementation Roadmap

The implementation should follow an incremental approach. Each phase must validate technical feasibility and evidence quality before expanding the feature.

| Phase | Activities | Deliverables | Estimated Duration |
|---|---|---|---|
| Phase 1: Discovery | Review Code0's current architecture, provider capabilities and source-access mechanisms. | Technical feasibility assessment and refined requirements. | 1 week |
| Phase 2: Evidence Prototype | Build a prototype that identifies technical claims and attaches source references. | Working evidence-generation prototype. | 2 weeks |
| Phase 3: Validation Layer | Implement reference-integrity checks and claim-support validation separately. | Validated evidence classification pipeline. | 2 weeks |
| Phase 4: UI Development | Implement evidence labels, expandable source details and editor navigation. | Integrated user interface. | 2 weeks |
| Phase 5: Testing | Conduct accuracy, usability, accessibility and performance testing. | Test report and resolved critical issues. | 2 weeks |
| Phase 6: Limited Release | Release to a controlled group, collect feedback and monitor quality. | Pilot evaluation and release recommendation. | 1 week |

**Estimated total: 10 weeks.**

These estimates are preliminary planning assumptions. Actual timelines depend on the existing Code0 architecture, provider APIs and availability of reliable source-access information.

### 21.1 Development Priorities

The recommended implementation order is:

1. Reliable source-reference retrieval.
2. Source-reference integrity validation.
3. Claim-support validation.
4. Evidence classification.
5. Evidence presentation and editor navigation.
6. Performance, accessibility and monitoring improvements.

Source reliability must be established before investing heavily in the interface.

---

## 22. Dependencies

Successful implementation depends on the following capabilities.

| Dependency | Importance | Description |
|---|---|---|
| Provider integration | Critical | Code0 must be able to access or receive reliable information about source files used during answer generation. |
| Source-reference tracking | Critical | File paths, line ranges and repository revisions must be recorded accurately. |
| Repository access | Critical | Validation must be able to inspect the relevant source without bypassing workspace permissions. |
| Claim extraction | High | Technical claims must be identified without incorrectly fragmenting the answer. |
| Evidence validation | Critical | A separate mechanism must assess whether referenced source actually supports each claim. |
| VS Code navigation | High | Developers must be able to open the referenced source location. |
| UI integration | High | Evidence indicators must fit naturally into the existing Code0 experience. |
| Testing infrastructure | High | Multiple repositories and independently reviewed claims are required for meaningful evaluation. |

### 22.1 Technical Feasibility Questions

Before implementation, the engineering team should investigate:

- Does each supported provider expose the files and source ranges used during answer generation?
- Can Code0 distinguish content actually supplied to the model from files merely discovered during search?
- Can repository revisions and source changes be tracked reliably?
- Can claim-support validation run independently of answer generation?
- What is the additional latency and cost of validation?
- How should the system behave when provider information is incomplete?

These questions must be answered during discovery rather than assumed to be supported by the current architecture.

---

## 23. Risks and Mitigation

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Incorrect source references | Developers may trust irrelevant code. | Validate file paths, line ranges and source revisions. |
| Incorrect claim-support classification | Unsupported claims may appear verified. | Use an independent support check and manually reviewed test datasets. |
| Provider limitations | Some source-access information may be unavailable. | Clearly communicate unavailable evidence and define provider-specific capabilities. |
| Increased latency | Slower responses may reduce usability. | Keep validation asynchronous where possible and measure latency. |
| Excessive evidence labels | Answers may become visually cluttered. | Restrict classification to meaningful technical claims. |
| False confidence | Developers may treat labels as guarantees of correctness. | Explain what each label establishes and what it cannot establish. |
| Source changes | Previously valid evidence may become outdated. | Associate references with repository revisions and detect changes. |
| Validation cost | Additional processing may increase operating costs. | Evaluate model usage, caching and validation frequency. |
| Incomplete repository search | Absence claims may be misleading. | Display search scope and limitations. |

---

## 24. Release Strategy

A staged release is recommended.

### Stage 1: Internal Prototype

- Test source-reference retrieval.
- Validate reference integrity.
- Evaluate claim-support classification.
- Identify provider-specific limitations.
- Do not expose unvalidated evidence labels to general users.

### Stage 2: Controlled Pilot

- Enable the feature for a limited group of developers.
- Collect feedback on clarity and usefulness.
- Measure accuracy, latency and verification time.
- Review incorrect or disputed evidence classifications.

### Stage 3: General Availability

Proceed only if the agreed accuracy and reliability targets are met.

The initial release should prioritise:

- Accurate source references.
- Clear evidence labels.
- Reliable editor navigation.
- Transparent validation failures.

Advanced features such as automated multi-file reasoning improvements can follow after the core experience is stable.

### 24.1 Go/No-Go Criteria

**Go:** Proceed when source references are reliable, evidence classifications meet the agreed quality thresholds, and user testing demonstrates measurable improvement.

**Conditional Go:** If source references are reliable but claim-support validation is not sufficiently accurate, release verified source links without strong evidence labels.

**No-Go:** Do not release the classification system if it regularly marks unsupported claims as Seen in Code or cannot reliably identify the source content used during answer generation.

---

## 25. Open Questions

The following questions require product and engineering decisions:

1. Should evidence validation be enabled by default or configurable by users?
2. Should all technical claims receive evidence labels, or only claims involving code behaviour?
3. How should Code0 handle claims supported by generated types, external libraries or configuration files?
4. Should evidence details be cached between follow-up questions?
5. How should the interface communicate different validation capabilities across providers?
6. What is the acceptable additional latency for evidence validation?
7. Should users be able to report incorrect evidence classifications directly?

These questions should be resolved through discovery, prototyping and user testing.

---

## 26. Final Product Recommendation

Evidence-Backed Findings should be prioritised as a reliability-focused improvement to Code0.

The evaluation of Code0 using the Excalidraw repository demonstrated its usefulness in exploring unfamiliar code, tracing execution paths and investigating error-handling behaviour. However, manually checking the resulting explanations required additional effort to distinguish direct source evidence from interpretation and runtime-dependent conclusions.

The proposed feature addresses this gap by connecting technical claims to their supporting source locations and communicating the strength and limitations of that evidence.

Its value is not in making every Code0 answer appear certain. Its value is in helping developers understand what the repository establishes, what has been inferred and what still requires verification.

The recommended approach is to establish reliable source-reference tracking first, validate claim support independently and introduce evidence labels only after accuracy has been demonstrated.

**Final recommendation:** Prioritise Evidence-Backed Findings as a trust and transparency improvement, beginning with a technically validated prototype and progressing to a controlled release based on measurable evidence quality.

---

## 27. PRD Completion Summary

This document defines the proposed Evidence-Backed Findings feature across:

- Product overview and problem definition.
- Product objectives and success criteria.
- Target users, personas and user stories.
- Feature workflow and functional requirements.
- Evidence classification and presentation.
- Non-functional requirements.
- Conceptual interface wireframes.
- Acceptance criteria.
- Testing and validation strategy.
- Success metrics and measurement.
- Implementation roadmap.
- Dependencies, risks and release strategy.
- Final product recommendation.

**Document Status:** Proposed Product Requirements Document  
**Product:** Code0  
**Feature:** Evidence-Backed Findings  
**Feature Status:** Proposed, not implemented  
**Priority:** High  
**Evaluation Basis:** Seven repository investigations using Excalidraw.