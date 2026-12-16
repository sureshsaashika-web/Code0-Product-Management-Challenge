# Product Requirements Document (PRD)

## Evidence-Backed Findings

**Product:** Code0  
**Platform:** Visual Studio Code Extension  
**Feature:** Evidence-Backed Findings  
**Document Type:** Product Requirements Document  
**Status:** Proposed  
**Priority:** High  
**Version:** 1.0

---

# 1. Executive Summary

Code0 is a VS Code extension designed to help developers understand unfamiliar codebases through AI-assisted code exploration.

When developers ask questions about a repository, Code0 can generate explanations about code structure, implementation details and relationships between files. However, developers still need to independently inspect the underlying source code to determine whether those explanations are adequately supported.

This creates a product opportunity: make technical explanations easier to verify by connecting important claims directly to relevant source code and communicating the strength and limitations of the available evidence.

**Evidence-Backed Findings** proposes a feature that associates technical claims in Code0 answers with supporting source references, validates those references and classifies the evidence.

The feature introduces four evidence classifications:

1. Seen in Code
2. Interpretation
3. Needs Runtime Check
4. No Source Found

The objective is not to guarantee that every AI-generated answer is correct. Instead, it is to help developers distinguish directly supported observations from interpretations, runtime-dependent conclusions and unsupported statements.

The proposed feature aims to reduce verification effort, improve developer confidence calibration and make Code0 more useful for investigating unfamiliar repositories.

# 2. Product Overview

## 2.1 Product Background

Code0 is an AI-assisted code exploration tool available as a Visual Studio Code extension.

Its purpose is to help developers understand codebases without manually navigating every file and dependency.

During the evaluation of Code0 using the Excalidraw repository, several investigations involved tracing implementation behaviour across multiple files.

Examples included:

- Understanding the repository structure.
- Tracing local scene-saving behaviour.
- Investigating browser storage quota handling.
- Identifying direct callers of `LocalData.save()`.
- Understanding image retrieval and loading.
- Examining error-handling paths.

These investigations demonstrated the importance of independently checking technical explanations against actual source code.

## 2.2 Proposed Feature

Evidence-Backed Findings connects important technical statements in Code0 responses to the source code that supports them.

It provides:

- Source references.
- File paths and line ranges.
- Evidence classifications.
- Source-reference validation.
- Claim-support validation.
- Explanations of evidence limitations.
- Navigation to the relevant code.

## 2.3 Feature Positioning

The feature is intended to complement Code0's existing AI-assisted investigation workflow.

It does not replace:

- Code review.
- Automated testing.
- Debugging.
- Developer judgement.
- Runtime verification.

It makes the process of evaluating AI-generated technical explanations more transparent.

# 3. Problem Statement

Developers working with unfamiliar repositories frequently face difficulty determining whether an explanation accurately represents the implementation.

AI-generated explanations can contain several types of statements:

- Direct observations from source code.
- Interpretations based on multiple code locations.
- Assumptions about runtime behaviour.
- Conclusions that lack sufficient supporting evidence.

Without clear source attribution, developers must manually search through files and reconstruct the reasoning behind an answer.

This increases verification effort and creates a risk that unsupported statements may be accepted without sufficient examination.

### Example from the Code0 evaluation

During the Excalidraw investigation, `FileManager.getFiles()` was examined to understand image retrieval.

The source showed that:

- File identifiers are registered as being fetched.
- Loading status is updated.
- Retrieval is attempted.
- Normal status updates occur within the successful execution path.
- Fetching markers are cleared in a `finally` block.

From this implementation, it was possible to identify a potential error-handling concern when retrieval rejects.

However, source inspection alone could not establish every possible runtime outcome.

This example demonstrates why technical explanations should distinguish between directly observed implementation details and conclusions requiring further verification.

### Core Problem

**Developers cannot efficiently determine which parts of an AI-generated technical explanation are directly supported by source code, which are interpretations and which require further verification.**

# 4. Product Objectives and Success Criteria

## 4.1 Primary Objectives

1. Improve the transparency of AI-generated technical explanations.
2. Connect important technical claims to relevant source code.
3. Help developers identify unsupported or partially supported statements.
4. Reduce the effort required to verify technical explanations.
5. Prevent source references from being presented as stronger evidence than they actually provide.

## 4.2 Success Criteria

| Objective | Success Measure | Target |
|---|---|---|
| Source accuracy | Valid source references | At least 95% |
| Classification reliability | Incorrect Seen in Code classifications | No more than 5% |
| Claim coverage | Eligible claims receiving appropriate evidence treatment | At least 90% |
| Unsupported claim detection | Unsupported claims correctly identified | At least 90% |
| Verification efficiency | Reduction in source-verification time | At least 25% |
| User understanding | Developers understanding evidence classifications | At least 85% |
| Trust calibration | No increase in unjustified confidence compared with baseline | Required |

These targets are proposed release goals and must be validated through controlled testing.

# 5. Target Users and Personas

## 5.1 Primary Persona: Developer Exploring an Unfamiliar Repository

**Profile:** A developer joining an existing project or investigating an unfamiliar open-source codebase.

**Needs:**
- Understand implementation details quickly.
- Locate the source behind an explanation.
- Verify technical claims.
- Identify missing information.

**Pain Points:**
- Large repository structures.
- Complex cross-file dependencies.
- Time-consuming manual verification.
- Difficulty distinguishing facts from assumptions.

**Expected Benefit:** Faster and more transparent code exploration.

## 5.2 Secondary Persona: Junior Developer

**Profile:** A developer with limited experience navigating large software projects.

**Needs:**
- Understand where technical explanations originate.
- Learn how implementation details connect.
- Recognise when additional verification is required.

**Pain Points:**
- Difficulty evaluating AI-generated answers.
- Limited experience identifying implementation risks.
- Dependence on explanations without understanding their evidence.

**Expected Benefit:** Better learning and more independent technical judgement.

## 5.3 Secondary Persona: Experienced Developer

**Profile:** An experienced engineer reviewing unfamiliar modules or investigating a technical issue.

**Needs:**
- Quickly inspect relevant implementation details.
- Verify claims without repeatedly searching manually.
- Identify assumptions and unresolved questions.

**Expected Benefit:** Reduced investigation overhead.

# 6. User Stories

| ID | User Story | Priority |
|---|---|---|
| US-01 | As a developer, I want to see the source behind a technical claim so that I can verify it. | Must |
| US-02 | As a developer, I want to understand whether a claim is directly observed or inferred. | Must |
| US-03 | As a developer, I want to know when a conclusion requires runtime verification. | Must |
| US-04 | As a developer, I want unsupported claims to be identified rather than presented as established facts. | Must |
| US-05 | As a developer, I want to open the referenced source location directly. | Must |
| US-06 | As a developer, I want to inspect an explanation of why a source supports a claim. | Should |
| US-07 | As a developer, I want to know whether a referenced source has changed. | Should |
| US-08 | As a developer, I want to understand the limitations of repository searches used to support absence claims. | Should |

# 7. User Needs and Product Prioritisation

## 7.1 Must-Have Needs

- Relevant source references.
- Evidence classification.
- Source-reference integrity checks.
- Claim-support validation.
- Identification of unsupported statements.
- Navigation to source code.
- Clear handling of validation failures.

## 7.2 Should-Have Needs

- Expandable evidence explanations.
- Repository revision tracking.
- Source freshness indicators.
- Search-scope information for absence claims.

## 7.3 Could-Have Needs

- Evidence export.
- Investigation history integration.
- Custom evidence filters.
- Comparison of evidence across repository revisions.

## 7.4 Out of Scope

The initial release will not attempt to:

- Prove that an entire AI-generated answer is correct.
- Guarantee runtime behaviour through static inspection.
- Replace automated tests or debugging.
- Automatically detect every possible dependency.
- Modify source code.
- Provide numerical confidence scores without a validated basis.

# 8. Proposed User Workflow

The feature should integrate into the existing Code0 question-and-answer experience.

### Workflow

1. Developer opens a repository in VS Code.
2. Developer asks Code0 a technical question.
3. Code0 generates an answer.
4. The system identifies eligible technical claims.
5. Supporting source references are retrieved.
6. Source references are checked for integrity.
7. Claim-support validation is performed independently.
8. Eligible claims receive evidence classifications.
9. Evidence information appears alongside the answer.
10. Developer opens the referenced code and continues investigating.

### Expected Outcome

The developer can understand both the technical explanation and the evidence supporting it without leaving the normal VS Code workflow.

# 9. Evidence Classification Model

The feature introduces four classifications.

## 9.1 Seen in Code

Used when the referenced source directly demonstrates the technical statement and both source-reference integrity and claim-support validation succeed.

Example:

A source line directly calls `LocalData.save()` from an `onChange()` handler.

This can be classified as Seen in Code if the referenced source and claim are independently validated.

## 9.2 Interpretation

Used when a statement is inferred from multiple source locations or when the conclusion goes beyond what an individual source directly demonstrates.

Example:

A conclusion about how multiple saving functions interact may require examining several files and combining their implementation details.

## 9.3 Needs Runtime Check

Used when a conclusion depends on execution conditions that static source inspection cannot establish.

Examples:

- Actual browser storage behaviour.
- Timing-dependent interactions.
- External service responses.
- Environment-specific behaviour.

## 9.4 No Source Found

Used when the system cannot identify adequate supporting source code for a technical claim.

The interface should communicate what was searched and avoid presenting an unsupported claim as verified.

## 9.5 Classification Principles

- A source reference alone does not prove a claim.
- Source location validation and claim-support validation are separate.
- Partially supported claims must not receive Seen in Code.
- Runtime-dependent conclusions must remain distinguishable from static observations.
- Unavailable validation must never be represented as successful validation.

# 10. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Identify important technical claims in generated answers. | Must |
| FR-02 | Retrieve potential supporting source references for eligible claims. | Must |
| FR-03 | Display relevant file paths and line ranges. | Must |
| FR-04 | Classify eligible claims using the four evidence labels. | Must |
| FR-05 | Validate source-reference integrity separately from claim support. | Must |
| FR-06 | Identify unsupported and partially supported claims. | Must |
| FR-07 | Identify claims requiring runtime verification. | Must |
| FR-08 | Allow developers to navigate to referenced source locations. | Must |
| FR-09 | Display expandable explanations of supporting evidence. | Should |
| FR-10 | Detect when referenced source files have changed. | Should |
| FR-11 | Record the repository revision associated with each evidence reference. | Must |
| FR-12 | Verify that referenced files, line ranges and source content correspond to the recorded revision. | Must |
| FR-13 | Record the search scope and method used when making claims about missing or absent code. | Must |
| FR-14 | Preserve the original answer and communicate validation limitations when evidence validation is unavailable. | Must |

# 11. Evidence Presentation

## 11.1 Evidence Display

Evidence should appear alongside the relevant technical claim rather than in a separate, disconnected reference list.

Each eligible claim should display:

- Original technical statement.
- Evidence classification.
- Supporting file path and line range, where available.
- Short explanation of the relationship between the source and the claim.
- Source freshness status.

## 11.2 Expanded Evidence Details

Developers should be able to inspect:

- Relevant source-code preview.
- Repository revision.
- Source-reference validation result.
- Claim-support validation result.
- Known assumptions and limitations.
- Whether the source has changed.

## 11.3 Source Navigation

Selecting a source reference should open the corresponding file in VS Code at the relevant location.

If the file has moved, changed or been deleted, the interface should communicate that the reference may no longer represent the current implementation.

## 11.4 Presentation Principles

The interface should:

- Keep the original answer readable.
- Avoid excessive labels.
- Use descriptive text instead of relying on colour alone.
- Make source navigation straightforward.
- Clearly distinguish unavailable evidence from verified evidence.

# 12. Special Handling and Edge Cases

## 12.1 Partially Supported Claims

When source code supports only part of a statement, the system should narrow the claim or communicate that its evidence is partial.

It must not present a partially supported statement as fully verified.

## 12.2 Absence Claims

Statements such as "no other function calls this method" require additional care.

The system should record:

- Repository and revision searched.
- Search method used.
- Relevant search scope.
- Known exclusions and limitations.

A search result should not automatically be treated as proof that no dynamic or external reference exists.

## 12.3 Runtime-Dependent Claims

When a conclusion depends on execution conditions, environment configuration or external services, the system should use Needs Runtime Check where appropriate.

Static source inspection must not be represented as proof of runtime behaviour.

## 12.4 Changed or Unavailable Sources

If a referenced source file changes after answer generation, the system should mark the reference as potentially outdated.

If a file or revision cannot be retrieved, the system should communicate that the evidence is unavailable.

## 12.5 Validation Failure

If source retrieval or claim-support validation fails:

- The original answer must remain available.
- The affected evidence status must be communicated.
- Seen in Code must not be assigned without successful validation.
- Developers should be able to continue investigating manually.

# 13. Proposed User Workflow Diagram

```text
Developer submits a code question
                 |
                 v
       Code0 generates an answer
                 |
                 v
       Identify technical claims
                 |
                 v
      Retrieve supporting sources
                 |
                 v
       Validate source references
                 |
                 v
       Validate claim support
                 |
                 v
       Classify eligible claims
                 |
        +--------+--------+
        |                 |
        v                 v
 Evidence available   Validation incomplete
        |                 |
        v                 v
 Display evidence    Preserve original answer
 and source links    and disclose limitations
        |                 |
        v                 |
 Developer opens          |
 source and verifies      |
        |                 |
        +--------+--------+
                 |
                 v
       Developer continues
       investigation
```

This diagram represents proposed behaviour and does not describe an implemented Code0 capability.

# 14. Non-Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| NFR-01 | Evidence processing must not block access to the original answer. | Must |
| NFR-02 | Source references must be associated with the correct repository revision. | Must |
| NFR-03 | Evidence validation must provide a clear failure state. | Must |
| NFR-04 | The interface must support keyboard navigation. | Must |
| NFR-05 | Evidence labels must not rely on colour alone. | Must |
| NFR-06 | Source previews must respect repository access and file-exclusion rules. | Must |
| NFR-07 | Evidence processing should minimise unnecessary latency and model usage. | Should |
| NFR-08 | Source-reference validation must not prevent the primary answer from being displayed. | Must |
| NFR-09 | Validation processing time and failure rates must be measurable. | Must |
| NFR-10 | If validation is unavailable, the interface must explicitly communicate that state. | Must |
| NFR-11 | Source references must remain associated with the repository revision against which they were evaluated. | Must |

# 15. Conceptual Interface Wireframes

The following wireframes illustrate the proposed interface. They are conceptual representations, not existing Code0 screens.

## 15.1 Screen 1: Answer with Evidence

```text
+------------------------------------------------------+
| Code0                                                |
+------------------------------------------------------+
| Question: How does image retrieval handle failures? |
|                                                      |
| Answer                                               |
|                                                      |
| File retrieval occurs through FileManager.getFiles() |
|                                                      |
| [Seen in Code]                                       |
| Source: FileManager.ts                               |
| Lines: Relevant implementation range                |
|                                                      |
| [View Source] [Expand Evidence]                      |
|                                                      |
|------------------------------------------------------|
| Additional Finding                                   |
|                                                      |
| If retrieval rejects, normal status updates may be   |
| skipped while the finally block clears markers.      |
|                                                      |
| [Interpretation]                                     |
| Source: FileManager.ts                               |
|                                                      |
| [View Source] [Expand Evidence]                      |
+------------------------------------------------------+
```

## 15.2 Screen 2: Expanded Evidence Details

```text
+------------------------------------------------------+
| Evidence Details                                     |
+------------------------------------------------------+
| Claim                                                |
| Retrieval failures may bypass normal status updates.|
|                                                      |
| Classification: Interpretation                      |
|                                                      |
| Source Reference                                     |
| File: FileManager.ts                                 |
| Repository revision: Recorded revision               |
|                                                      |
| Validation                                           |
| Reference integrity: Verified                        |
| Claim support: Validation result                     |
|                                                      |
| Evidence Explanation                                 |
| The finally block clears fetching markers.           |
| Normal status updates occur within the try path.      |
|                                                      |
| Limitations                                          |
| Runtime behaviour requires additional verification. |
|                                                      |
| [Open Source] [Close]                                |
+------------------------------------------------------+
```

The actual interface should display the result of validation rather than assuming a fixed classification.

# 16. Acceptance Criteria

The feature will be considered ready for controlled release when the following conditions are satisfied.

| ID | Acceptance Criterion |
|---|---|
| AC-01 | Eligible technical claims receive relevant source references where supporting evidence is available. |
| AC-02 | Source references identify the correct repository file and line range. |
| AC-03 | Each eligible claim receives an appropriate evidence classification. |
| AC-04 | A claim is labelled Seen in Code only when both reference integrity and claim-support validation succeed. |
| AC-05 | Unsupported claims are identified as No Source Found when no adequate supporting evidence exists. |
| AC-06 | Partially supported claims are narrowed or classified more cautiously. |
| AC-07 | Runtime-dependent claims are identified when static source inspection is insufficient. |
| AC-08 | Developers can navigate from an evidence reference to the relevant source location. |
| AC-09 | Modified or unavailable source references are clearly identified. |
| AC-10 | Absence claims communicate their search scope and limitations. |
| AC-11 | Validation failures do not remove or block access to the original answer. |
| AC-12 | Evidence explanations remain understandable and accessible through keyboard navigation and screen readers. |
| AC-13 | Evidence labels do not rely on colour alone. |
| AC-14 | The feature meets the agreed accuracy, reliability and performance thresholds before general release. |

# 17. Quality Validation

## 17.1 Evidence Accuracy

Source references should be checked against the actual repository revision.

The validation process should distinguish between:

- Correct source location.
- Relevant but insufficient source.
- Incorrect source reference.
- Unavailable or outdated source.

## 17.2 Classification Accuracy

A manually reviewed dataset should be used to evaluate evidence classifications.

At least two independent reviewers should assess a representative sample of claims. Disagreements should be reviewed before establishing the expected classification.

## 17.3 User Experience Validation

User testing should evaluate whether developers can:

- Understand why a claim received its classification.
- Locate the supporting source.
- Identify unsupported conclusions.
- Recognise when runtime testing is necessary.
- Continue using the original answer when validation is unavailable.

## 17.4 Accessibility Validation

The interface should be tested for:

- Keyboard navigation.
- Screen-reader compatibility.
- Readable evidence labels.
- Descriptive interaction controls.
- Clear distinction between evidence states.

## 17.5 Release Quality Gate

The feature should not proceed to general availability unless source-reference accuracy, classification reliability and usability meet the agreed release criteria.

If claim-support validation is not sufficiently reliable, Code0 should consider an initial release limited to verified source navigation without strong evidence classifications.

# 18. Testing Strategy

Testing should evaluate the feature at three levels:

1. Functional testing.
2. Evidence-quality testing.
3. User experience testing.

## 18.1 Functional Testing

Verify that:

- Claims are identified correctly.
- Source references are generated.
- Evidence labels are displayed.
- Source navigation works.
- Changed sources are identified.
- Validation failures are communicated.

## 18.2 Evidence-Quality Testing

Use a manually reviewed dataset containing:

- Directly supported claims.
- Partially supported claims.
- Inferred claims.
- Runtime-dependent claims.
- Unsupported claims.
- Incorrect source references.
- Outdated source references.

Compare system output against the expected results.

## 18.3 User Experience Testing

Ask developers to complete realistic code-investigation tasks with and without the feature.

Measure verification time, navigation effort and their understanding of evidence limitations.

# 19. Test Scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| T-01 | Direct source statement | Correct source and Seen in Code when both validations pass. |
| T-02 | Claim supported by multiple files | Relevant references are displayed and the conclusion is appropriately classified. |
| T-03 | Partially supported statement | Claim is narrowed or classified cautiously. |
| T-04 | Runtime-dependent conclusion | Needs Runtime Check is displayed where appropriate. |
| T-05 | No supporting source | No Source Found is displayed. |
| T-06 | Invalid file reference | The reference is rejected or marked unavailable. |
| T-07 | Incorrect line range | The system does not treat the reference as valid. |
| T-08 | Source changed after answer generation | The reference is marked potentially outdated. |
| T-09 | Repository revision unavailable | Validation limitation is communicated. |
| T-10 | Absence claim | Search scope and limitations are displayed. |
| T-11 | Evidence validation service failure | Original answer remains accessible. |
| T-12 | Keyboard-only interaction | All evidence controls remain accessible. |

# 20. Evaluation Dataset and Measurement Plan

## 20.1 Dataset Construction

The evaluation dataset should contain representative questions from multiple repositories.

It should include different programming languages where supported, different repository sizes and different levels of code complexity.

Each test case should include:

- Developer question.
- Generated answer.
- Individual technical claims.
- Expected evidence classification.
- Expected source references.
- Reviewer explanation.
- Known limitations.

## 20.2 Independent Review

Two reviewers should independently assess a representative sample.

They should evaluate:

1. Whether the source reference is correct.
2. Whether the cited source supports the claim.
3. Whether the evidence classification is appropriate.
4. Whether the explanation communicates relevant limitations.

Disagreements should be resolved through review.

## 20.3 Comparative Evaluation

Compare two workflows:

**Baseline:** Developer uses Code0 and manually verifies its answers.

**Proposed:** Developer uses Code0 with Evidence-Backed Findings.

Measure:

- Time required to verify claims.
- Number of source-navigation steps.
- Correct identification of unsupported claims.
- Developer understanding of evidence limitations.
- User confidence compared with actual evidence quality.

## 20.4 Success Metrics

| Metric | Measurement Method | Target |
|---|---|---|
| Citation accuracy | Percentage of valid source references | >=95% |
| Seen in Code error rate | Incorrectly labelled direct claims | <=5% |
| Claim coverage | Eligible claims receiving evidence treatment | >=90% |
| Unsupported claim detection | Correctly identified unsupported claims | >=90% |
| Verification time | Comparison with baseline workflow | 25% reduction |
| User clarity | Positive responses in user evaluation | >=85% |
| Trust calibration | Comparison of confidence and actual correctness | No regression |

These are proposed targets. Actual performance must be established through testing.

# 21. Implementation Roadmap

The implementation should proceed in phases.

| Phase | Activities | Expected Deliverable |
|---|---|---|
| Phase 1: Discovery | Review current Code0 answer generation, file access and source-reference capabilities. | Technical feasibility assessment |
| Phase 2: Validation Prototype | Test source-reference integrity and independent claim-support validation. | Working validation prototype |
| Phase 3: MVP Development | Implement claim identification, evidence classification and source navigation. | Functional MVP |
| Phase 4: Integration | Integrate the feature into the Code0 answer interface. | Integrated feature |
| Phase 5: Evaluation | Run accuracy tests and developer usability studies. | Evaluation report |
| Phase 6: Controlled Release | Release to a limited group and monitor performance. | Controlled release |

### MVP Scope

The first release should prioritise:

- Eligible technical claim identification.
- Source references.
- Source-reference integrity checks.
- Claim-support validation.
- Four evidence classifications.
- Source navigation.
- Clear validation failure states.

Advanced evidence export and investigation-history features can be considered later.

# 22. Dependencies

The feature depends on several technical and product capabilities.

## 22.1 Source Access

Code0 must be able to retrieve the relevant source content and associate it with the current repository.

## 22.2 Repository Revision Information

The system needs a reliable way to identify the repository revision associated with an answer.

## 22.3 Claim Identification

The system needs to distinguish technical claims that require evidence from general explanations, suggestions and conversational content.

## 22.4 Validation Mechanism

Source-reference integrity and claim-support validation must operate as separate checks.

## 22.5 VS Code Integration

The feature requires reliable navigation from evidence references to files and line ranges within the editor.

## 22.6 Provider Compatibility

The evaluation must determine whether the available AI provider and execution environment expose enough information to support reliable evidence tracking.

If necessary information is unavailable, the interface must disclose the limitation rather than imply complete validation.

# 23. Risks and Mitigation

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Incorrect source references | Developers may inspect irrelevant code. | Validate paths, line ranges and repository revisions. |
| Incorrect claim-support validation | Unsupported claims may appear verified. | Evaluate the validator independently using reviewed examples. |
| Overconfidence | Developers may treat labels as guarantees. | Explain limitations and avoid numerical confidence claims. |
| Missing dynamic relationships | Some implementation behaviour may not be captured. | Communicate search scope and known exclusions. |
| Increased response latency | Slower investigation experience. | Optimise validation and preserve access to the original answer. |
| Additional model or service cost | Increased operating expenses. | Measure usage and prioritise eligible claims. |
| Source changes | References may become outdated. | Track revisions and detect source changes. |
| Validation service failure | Evidence may be unavailable. | Provide explicit failure states and retain the original answer. |
| Excessive interface information | Developers may find answers difficult to read. | Use compact labels and expandable evidence details. |

# 24. Release Strategy

## 24.1 Internal Testing

Begin with controlled testing using known repositories and manually verified examples.

Validate source-reference integrity, claim-support accuracy and failure handling.

## 24.2 Limited Developer Release

Release the feature to a small group of developers.

Collect feedback about:

- Evidence clarity.
- Source navigation.
- Classification usefulness.
- Response performance.
- Missing or incorrect evidence.

## 24.3 General Availability

Proceed to general availability only after the agreed quality gates are met.

If claim-support validation is not reliable enough, release a reduced version that provides validated source navigation without strong evidence classifications.

## 24.4 Post-Release Monitoring

Monitor:

- Invalid reference rates.
- Classification errors.
- Validation failures.
- Processing time.
- Developer feedback.
- Usage of evidence navigation.

# 25. Open Questions

The following questions require technical discovery before implementation.

1. Can Code0 reliably capture the exact source content supplied to the AI provider?
2. Can source-reference integrity be checked independently of the language model?
3. Which claim-support validation approach provides sufficient accuracy?
4. How should the system handle dynamically resolved calls and external dependencies?
5. What is the acceptable additional response latency?
6. How should evidence be handled when the repository changes during an investigation?
7. Which programming languages can be supported in the initial release?
8. Can the existing Code0 interface accommodate evidence details without creating unnecessary complexity?

These questions should be resolved during discovery and prototype development.

# 26. Product Recommendation

Evidence-Backed Findings is recommended as a high-priority product improvement for Code0.

The feature addresses an important challenge in AI-assisted code exploration: developers need to evaluate not only what an AI system explains, but also the source evidence behind its explanations.

The proposed approach creates a clear distinction between directly supported implementation details, interpretations, runtime-dependent conclusions and unsupported statements.

However, the feature's value depends on the reliability of its source-reference and claim-support validation mechanisms.

Implementation should therefore begin with a technical feasibility assessment and a validation prototype.

If reliable claim-support validation cannot be achieved, Code0 should initially provide source navigation and transparent reference information without presenting strong evidence classifications.

**The product principle is simple: make technical explanations easier to verify without presenting AI-generated conclusions as unquestionable facts.**

# 27. Completion Summary

This PRD defines the proposed Evidence-Backed Findings feature for Code0.

It includes:

- Product overview and problem definition.
- Product objectives and success criteria.
- Target personas and user stories.
- User needs and prioritisation.
- Evidence classification model.
- Functional and non-functional requirements.
- User workflow and conceptual diagrams.
- Evidence presentation and edge-case handling.
- Conceptual interface wireframes.
- Acceptance criteria.
- Quality validation and testing strategy.
- Evaluation dataset and measurement plan.
- Implementation roadmap.
- Dependencies and risks.
- Release strategy and open questions.
- Final product recommendation.

The feature is a proposal based on the Code0 evaluation. It has not been implemented or verified as an existing Code0 capability.

**Final Recommendation:** Proceed with technical discovery and a validation prototype before committing to full implementation.