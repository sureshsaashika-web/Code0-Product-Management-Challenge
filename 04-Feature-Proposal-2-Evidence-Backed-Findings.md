# Feature Proposal 2: Evidence-Backed Findings

**Product:** Code0 (VS Code extension)  
**Category:** Answer reliability and source attribution  
**Status:** Proposed, not implemented  
**Priority:** High  
**Evidence Level:** Observed during repository evaluation

## 1. Executive Summary

Evidence-Backed Findings connects important technical claims in Code0 responses to the source code supporting them.

The feature aims to help developers verify AI-generated explanations more efficiently by providing source references, evidence classifications, and clear indications of claims that require further investigation.

During the Excalidraw evaluation, several Code0 explanations required manual verification against source files. It was also necessary to distinguish directly supported implementation behaviour from interpretations and possible runtime risks.

Evidence-Backed Findings addresses this challenge by making the relationship between a technical claim and its supporting evidence visible.

The feature does not guarantee that every AI-generated statement is correct. Instead, it provides a structured way to inspect the evidence, identify limitations, and make independent technical judgements.

## 2. Problem Statement

Developers investigating unfamiliar repositories often rely on AI-generated explanations to understand functions, dependencies, data flows, and error-handling behaviour.

However, an explanation may contain different types of statements:

- Facts directly visible in source code.
- Interpretations derived from multiple functions or files.
- Possible runtime behaviour that cannot be established through static inspection.
- Claims for which sufficient supporting evidence is unavailable.

When these statements are presented without clear distinctions or source references, developers must manually verify them.

During the Excalidraw evaluation, the investigation of `FileManager.getFiles()` revealed a useful example.

The function performs file retrieval and uses a `finally` block to clear fetching markers. However, if the underlying retrieval operation rejects, the normal success and error status updates may not execute.

The source code supports the control-flow observation. Whether this produces a particular user-visible failure depends on additional runtime conditions.

This distinction is important because a source-code observation should not automatically be presented as a confirmed runtime outcome.

**Problem Statement:** Developers need a reliable way to inspect the source evidence behind AI-generated technical claims and understand whether each conclusion is directly supported, inferred, or requires further validation.

## 3. Proposed Solution

Introduce an Evidence-Backed Findings layer within Code0 responses.

For important technical claims, the feature should provide:

1. A source file reference.
2. Relevant line numbers.
3. A supporting code snippet.
4. An evidence classification.
5. A short explanation of why the classification was assigned.
6. An indication when the supporting source cannot be verified.

The feature should allow developers to move from an AI-generated explanation to the actual implementation without manually searching the entire repository.

## 4. Evidence Classification

The initial version should use four user-facing classifications.

| Classification | Meaning |
|---|---|
| Seen in Code | The claim is directly supported by the inspected source and passes source-reference and claim-support validation. |
| Interpretation | The conclusion is derived from one or more source-code observations but is not directly established by a single piece of evidence. |
| Needs Runtime Check | The claim depends on runtime conditions or behaviour that static source inspection alone cannot establish. |
| No Source Found | Sufficient supporting source evidence could not be identified. |

### 4.1 Seen in Code

Use this classification when the inspected source directly supports the technical claim and the associated source reference and support validation both pass the required checks.

Example:

"The `finally` block removes the requested file IDs from the fetching map."

This is a directly inspectable source-code observation.

### 4.2 Interpretation

Use this classification when a conclusion requires combining multiple source-code observations.

Example:

"The saving workflow connects the application change handler to local persistence and file-storage operations."

This requires understanding relationships across multiple functions.

### 4.3 Needs Runtime Check

Use this classification when the behaviour depends on conditions that cannot be established through static inspection alone.

Example:

"A rejected IndexedDB operation may prevent the expected file-status update from occurring."

The source may reveal the relevant control flow, but runtime testing is needed to establish the actual outcome under specific conditions.

### 4.4 No Source Found

Use this classification when Code0 cannot identify sufficient source evidence for a claim.

The interface should explain what additional files, references, or runtime observations may help investigate the question.

It must not silently present unsupported claims as verified findings.

## 5. Target Users

### Primary Users

- Developers investigating unfamiliar repositories.
- Developers performing debugging and code reviews.
- Developers analysing application workflows.
- Developers validating AI-generated technical explanations.

### Secondary Users

- Technical leads reviewing implementation findings.
- Engineering teams evaluating AI-assisted development tools.
- Developers preparing code changes based on repository investigations.

## 6. User Stories

| ID | User Story | Expected Outcome |
|---|---|---|
| US-01 | As a developer, I want important technical claims to link to their source code so that I can inspect the implementation. | Direct source navigation. |
| US-02 | As a developer, I want to understand the evidence classification of a claim so that I can distinguish direct observations from interpretations. | Clear evidence distinctions. |
| US-03 | As a developer, I want to see the code supporting a finding so that I can verify its accuracy. | Faster manual verification. |
| US-04 | As a developer, I want to know when a conclusion requires runtime validation so that I do not mistake a possible behaviour for a confirmed outcome. | Better technical judgement. |
| US-05 | As a developer, I want unsupported claims to be identified so that I know when additional investigation is necessary. | Reduced false confidence. |
| US-06 | As a developer, I want to know when referenced source files have changed so that I can distinguish original evidence from current implementation. | Source freshness awareness. |

## 7. Scope

### 7.1 Included in the First Version

- Claim-level source references.
- Relevant line ranges.
- Supporting code previews.
- Evidence classifications.
- Explanations for evidence classifications.
- Source-reference validation.
- Identification of changed or unavailable source files.
- Explicit handling of unsupported claims.
- Search-scope information for absence claims.

### 7.2 Out of Scope

- Guaranteeing the correctness of all AI-generated answers.
- Automatically proving runtime behaviour.
- Replacing code review or automated testing.
- Detecting every possible dependency in a repository.
- Providing numerical confidence scores without validated calibration.
- Automatically modifying repository source code.

## 8. Proposed User Workflow

1. The developer submits a technical question to Code0.
2. Code0 generates an explanation.
3. Important technical claims are identified.
4. The system associates each claim with available source evidence.
5. Source references are checked for integrity.
6. A separate validation process evaluates whether the evidence supports the claim.
7. Each claim receives an appropriate evidence classification.
8. The developer expands a finding to inspect its source reference and supporting code.
9. The developer independently verifies the implementation or performs additional runtime testing where necessary.

The primary answer should remain accessible even when evidence validation is delayed or unavailable.

## 9. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Identify important technical claims in generated responses. | Must Have |
| FR-02 | Associate claims with relevant source files where supporting evidence exists. | Must Have |
| FR-03 | Display source line references where reliable location information is available. | Must Have |
| FR-04 | Provide a supporting code preview for each source reference. | Must Have |
| FR-05 | Assign an appropriate evidence classification to each supported claim. | Must Have |
| FR-06 | Explain why an evidence classification was assigned. | Must Have |
| FR-07 | Identify claims for which sufficient supporting evidence cannot be found. | Must Have |
| FR-08 | Identify source references that have changed or become unavailable. | Must Have |
| FR-09 | Distinguish static source observations from claims requiring runtime validation. | Must Have |
| FR-10 | Record search scope for claims about the absence of a function or behaviour. | Should Have |
| FR-11 | Support navigation from findings to the corresponding editor location. | Must Have |
| FR-12 | Associate evidence references with the relevant repository revision where available. | Should Have |
| FR-13 | Display validation failures without blocking the primary response. | Must Have |
| FR-14 | Preserve the original response when evidence validation is unavailable. | Must Have |

## 10. Evidence Reference Presentation

Each important finding should appear in a structured format.

### Conceptual Example

```text
--------------------------------------------------
Finding 1

The finally block clears the fetching markers
after the file retrieval operation.

Evidence: SEEN IN CODE

Source:
excalidraw-app/data/FileManager.ts

Lines: Relevant finally block

[View Source] [Show Supporting Code]

--------------------------------------------------

Finding 2

A rejected retrieval operation may prevent the
normal file-status updates from executing.

Evidence: NEEDS RUNTIME CHECK

Source:
excalidraw-app/data/FileManager.ts

Reason:
The control flow shows that normal status
updates occur after the retrieval operation.

Additional runtime validation is required.

[View Source] [Show Supporting Code]

--------------------------------------------------
```

This is a conceptual interface, not an existing Code0 feature.

## 11. Source Reference Integrity

Each evidence reference should retain sufficient metadata to identify the original source:

- Repository identity.
- Repository revision or commit identifier, where available.
- Repository-relative file path.
- Original line range.
- Source content hash, where feasible.

The reference checker should distinguish between:

1. Source matches the original evidence.
2. Source has changed since the answer was generated.
3. Source is unavailable.
4. Reference cannot be verified.

A valid file path alone must not be treated as proof that the original evidence remains unchanged.

If the source has changed, Code0 should preserve the original evidence metadata and clearly identify the changed source.

It must not silently replace the original evidence with the current file contents.

## 12. Independent Support Validation

The support-validation process should evaluate each claim against its associated source evidence.

The validation result should use four internal outcomes:

| Result | Meaning |
|---|---|
| Supported | Evidence directly supports the claim. |
| Partially Supported | Evidence supports only part of the claim. |
| Not Supported | Evidence does not establish the claim. |
| Unable to Determine | Available evidence is insufficient for a reliable decision. |

Only claims passing the required validation threshold should receive the Seen in Code label.

Partially supported claims should be narrowed to the supported statement or assigned a more appropriate evidence classification.

The validation process should not be treated as infallible. Its performance must be measured against independently reviewed examples.

### 12.1 Validation Separation

Two checks should be evaluated independently:

**Source Reference Checker**

Verifies whether:

- The referenced file exists.
- The referenced line range is valid.
- The preview corresponds to the intended source.
- The source matches the recorded repository revision where possible.

**Claim Support Validator**

Evaluates whether the cited source actually supports the associated technical claim.

Passing the source-reference check alone must not automatically result in a Seen in Code classification.

## 13. Handling Absence Claims

Claims about the absence of a function, dependency, or behaviour require explicit search information.

For such findings, Code0 should record:

- Search scope.
- Search method.
- Repository revision.
- Known exclusions or limitations.

### Example

**Finding:** No additional direct calls to `LocalData.save()` were found.

**Search Scope:** TypeScript and TSX files in the current repository.

**Evidence Classification:** Interpretation.

**Limitation:** This search does not establish the absence of dynamic calls or references outside the searched scope.

The feature must not treat an unsuccessful search as proof that something does not exist.

## 14. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | Evidence references should not significantly interrupt the normal answer experience. |
| NFR-02 | Source previews should remain responsive for multiple findings. |
| NFR-03 | Evidence information should support keyboard navigation. |
| NFR-04 | Evidence classifications must not rely on colour alone. |
| NFR-05 | Source references must be associated with the correct answer. |
| NFR-06 | The original response must remain accessible when evidence validation fails. |
| NFR-07 | The interface must clearly identify unavailable evidence. |
| NFR-08 | Evidence validation must not block access to the primary generated response. |
| NFR-09 | The system should measure additional processing time introduced by validation. |
| NFR-10 | Validation failures must produce an explicit unavailable state rather than an unsupported evidence label. |
| NFR-11 | Source references must be associated with the correct repository revision wherever revision metadata is available. |

## 15. Acceptance Criteria

The feature will be considered ready for release evaluation when:

1. Important technical claims can be associated with relevant source references.
2. Source references display accurate file paths and available line ranges.
3. Supporting code previews correspond to the referenced source.
4. Evidence classifications distinguish direct source observations, interpretations, and runtime-dependent claims.
5. Claims without sufficient supporting evidence are not labelled as verified.
6. Source references can be checked against the original repository revision when that information is available.
7. Changed source files are identified without silently replacing the original evidence.
8. The support-validation process distinguishes supported, partially supported, unsupported, and indeterminate claims.
9. Absence claims include their search scope and known limitations.
10. Failure of the evidence-validation process does not prevent the primary answer from being displayed.
11. Validation latency and failure rates are measured during testing.
12. A valid source reference alone is insufficient to establish that a claim is supported.

## 16. Success Metrics

The feature should be evaluated using a controlled dataset containing technical claims from multiple repositories.

| Metric | Proposed Target |
|---|---|
| Source-reference accuracy | At least 95% |
| Incorrect Seen in Code classifications | No more than 5% |
| Coverage of eligible technical claims | At least 90% |
| Detection of unsupported claims | At least 90% |
| Reduction in time required to verify findings | At least 25% |
| User ability to distinguish source observations from runtime assumptions | At least 85% |
| Increase in false confidence compared with baseline | No increase |

### 16.1 Measurement Method

- Prepare a representative set of generated technical claims.
- Have two developers independently evaluate the claims and supporting source evidence.
- Resolve disagreements before establishing the reference labels.
- Compare Code0 classifications with the independently reviewed results.
- Measure source-reference accuracy separately from claim-support accuracy.
- Conduct usability tests to measure verification time and user understanding.

These targets are proposed validation thresholds, not measured performance results.

## 17. Risks and Mitigations

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Incorrect source references | Developers inspect irrelevant code. | Validate paths, ranges, and source versions. |
| Evidence supports only part of a claim | Users may overestimate correctness. | Use partial-support validation and narrow claims. |
| Validator produces incorrect classifications | False confidence in findings. | Evaluate against independently reviewed data. |
| Source changes after analysis | Original evidence may no longer match current code. | Preserve repository revision and source metadata. |
| Absence claims are treated as definitive | Developers may overlook unsearched references. | Record search scope and known limitations. |
| Additional validation increases latency or cost | Slower response experience. | Measure the accuracy-cost trade-off before implementation. |
| Validation service fails | Evidence labels may be unavailable. | Preserve the original response and display an unavailable state. |

## 18. Implementation Approach

### Phase 1: Technical Discovery

Investigate whether Code0 can reliably obtain:

- Source file references.
- Repository revision information.
- Relevant line ranges.
- File-access information.
- Source content or hashes.
- Information required for independent claim-support validation.

The discovery phase must distinguish between capabilities provided by Code0 and information exposed by the underlying AI provider.

### Phase 2: Reference Validation Prototype

Build a prototype that checks:

- File existence.
- Line-range validity.
- Source freshness.
- Repository revision association.

Evaluate source-reference accuracy independently.

### Phase 3: Claim Support Validation Trial

Develop a representative evaluation dataset.

Test the support validator against independently reviewed technical claims.

Measure:

- Supported-claim accuracy.
- Partial-support detection.
- Unsupported-claim detection.
- Indeterminate outcomes.
- Processing time.

Do not introduce user-facing evidence labels until the validation results meet the agreed thresholds.

### Phase 4: Interface Prototype

Create an interface displaying:

- Technical claims.
- Evidence classifications.
- Source references.
- Supporting code previews.
- Validation limitations.

Evaluate whether developers can verify findings more efficiently.

### Phase 5: Minimum Viable Product

Implement reliable source navigation and evidence classifications.

If claim-support validation does not achieve sufficient accuracy, release checked source navigation without the evidence labels.

### Phase 6: Evaluation

Conduct comparative usability testing with developers investigating unfamiliar repositories.

Measure verification time, source-reference accuracy, claim-support accuracy, and user confidence.

## 19. Dependencies

The proposed feature depends on:

- Reliable source-reference information.
- Repository revision metadata where available.
- File-access or context information.
- A source-reference validation mechanism.
- An independent claim-support validation process.
- VS Code editor navigation.
- A representative evaluation dataset.

The implementation scope depends on the capabilities exposed by Code0 and its underlying AI providers.

## 20. Revised Discovery Decision

Proceed only after establishing that Code0 can obtain reliable source references and sufficient file-access information.

The accuracy trial should evaluate the reference checker and support validator separately.

If claim-level support validation does not meet the proposed accuracy threshold, release checked source navigation without evidence labels.

The feature should improve developer judgement, not replace it.

## 21. Final Recommendation

Evidence-Backed Findings is a strong candidate for further development because it addresses a central challenge identified during the Excalidraw evaluation: the effort required to verify AI-generated technical explanations.

Its value depends on the reliability of the evidence and validation mechanisms.

A source reference should not automatically be treated as proof of a claim, and an automated validator should not be treated as infallible.

Code0 should therefore prioritise source-reference integrity, independent claim-support validation, transparent evidence classifications, and explicit handling of uncertainty.

The recommended approach is to validate the technical foundations first, conduct an accuracy trial, and then introduce the user-facing experience.

**Feature Status:** Proposed, not implemented.
