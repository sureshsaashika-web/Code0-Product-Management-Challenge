# Code0: Product Improvement Opportunities

## 1. Executive Summary

Code0 helps developers understand unfamiliar codebases through AI-assisted code exploration. The larger product opportunity is to help developers not only understand its explanations, but also **assess their reliability, verify their accuracy, and navigate the underlying code efficiently.**

This assessment is based on a hands-on evaluation of the Code0 VS Code extension using the Excalidraw repository. Seven connected investigations examined repository structure, saving workflows, storage failures, dependency relationships, and image-loading behaviour.

Three opportunities emerged as the strongest candidates for further product development:

1. **Context Coverage Status:** Make the scope of repository information used in an investigation visible.
2. **Evidence-Backed Findings:** Connect technical claims to source code and distinguish directly supported behaviour from interpretation.
3. **Cross-File Flow Map:** Help developers visually trace how a feature moves across functions and modules.

These recommendations focus on improving transparency, evidence reliability, and codebase navigation.

---

## 2. Evaluation Evidence and Prioritisation

The opportunities are classified according to the strength of evidence collected during the evaluation.

| Evidence Level | Definition |
|---|---|
| Observed | A specific friction point or limitation encountered during hands-on evaluation. |
| Inferred | A product need identified from the investigation workflow, although an existing product deficiency was not conclusively established. |
| Hypothesis | A potential improvement that requires further user research and validation. |

Priorities indicate a proposed sequence for investigation and prototyping, not a confirmed engineering roadmap.

| Priority | Meaning |
|---|---|
| Now | Strong candidates for initial prototyping and user validation. |
| Next | Valuable improvements to explore after the initial recommendations. |
| Later | Opportunities that should be considered once user demand is established. |

### 2.1 Prioritised Opportunity Matrix

| ID | Opportunity | Evidence | Impact | Estimated Effort | Priority |
|---|---|---|---|---|---|
| 1 | Context Coverage Status | Observed | High | Low | Now |
| 2 | Evidence-Backed Findings | Observed | High | Medium | Now |
| 3 | Cross-File Flow Map | Inferred | High | High | Now |
| 4 | Verification Steps and Test Ideas | Observed | High | Medium | Next |
| 5 | Failure-Path Analysis | Inferred | High | Medium | Next |
| 6 | Setup and Provider Diagnostics | Observed | Medium | Low | Next |
| 7 | Investigation History and Export | Inferred | Medium | Medium | Later |
| 8 | Guided Investigation Templates | Hypothesis | Medium | Low | Later |
| 9 | Test-to-Code Traceability | Inferred | High | Medium | Next |
| 10 | Duplicate and Alternative Implementation Detection | Hypothesis | Medium | High | Later |

**Estimation note:** Impact and effort are preliminary product assessments. Engineering complexity, dependencies, and implementation costs have not yet been evaluated.

---

## 3. Recommended Product Opportunities

### Opportunity 1: Context Coverage Status

**Problem Statement**

During the evaluation, Code0 indicated that the Excalidraw repository was not indexed, while continuing to inspect and analyse its source files.

This created uncertainty about the scope of repository context available to the analysis. A developer may receive an explanation without knowing whether it is based on a broad repository understanding or a limited set of inspected files.

**Target User**

Developers exploring unfamiliar repositories, particularly new contributors and developers investigating large codebases.

**User Story**

As a developer, I want to understand which parts of my repository Code0 has accessed during an investigation, so that I can judge the scope and limitations of its answer.

**Proposed First Version**

- Display a repository context status: Indexed, Partially Indexed, or Direct File Analysis.
- Show the files consulted during each investigation.
- Identify relevant files that were not inspected, where this information is available.
- Provide a short explanation of what each status means.
- Clearly distinguish repository indexing from the files actually used to generate an individual answer.

**Expected User Value**

- Reduces uncertainty about analysis coverage.
- Helps developers identify missing context.
- Improves transparency and trust.
- Makes it easier to decide when additional investigation is necessary.

**Success Metrics**

- Percentage of users who correctly identify the context used for an answer.
- Reduction in user-reported uncertainty about repository coverage.
- Percentage of investigations where users can locate the relevant source files.

**Primary Risk**

An Indexed status could be interpreted as a guarantee of complete or correct analysis.

The interface should explicitly communicate that indexing status describes available repository context, not answer accuracy.

---

### Opportunity 2: Evidence-Backed Findings

**Problem Statement**

During the evaluation, several Code0 explanations required manual verification against source files. It was also necessary to distinguish confirmed implementation behaviour from possible runtime risks.

Without clear evidence references and evidence classifications, developers may spend additional time validating findings or misunderstand the certainty of an AI-generated conclusion.

**Target User**

Developers performing debugging, code reviews, impact analysis, and technical investigations.

**User Story**

As a developer, I want important technical claims to reference their supporting source code and evidence level, so that I can verify findings efficiently and understand which conclusions need further investigation.

**Proposed First Version**

Attach evidence to important technical findings through:

- Clickable source file paths and line references.
- Relevant code snippets supporting each claim.
- Three evidence classifications:

  1. **Seen in Code:** Directly supported by the inspected implementation and passed source-reference and claim-support validation.
  2. **Interpretation:** A conclusion derived from multiple pieces of source-code evidence.
  3. **Needs Runtime Check:** A behaviour that cannot be confirmed through static source inspection alone.

- A short explanation describing why each classification was assigned.
- A clear indication when evidence cannot be verified.

**Expected User Value**

- Reduces manual verification effort.
- Makes AI-generated explanations easier to audit.
- Helps developers distinguish implementation facts from assumptions.
- Improves confidence in technical investigations.

**Success Metrics**

- Average time taken to verify a generated finding.
- Percentage of sampled claims with relevant and accurate source references.
- Percentage of users who correctly distinguish directly supported behaviour from runtime assumptions.

**Primary Risk**

Incorrect source references or misleading evidence labels could create false confidence.

Evidence links and classifications should therefore be independently tested for accuracy before release.

---

### Opportunity 3: Cross-File Flow Map

**Problem Statement**

Understanding a feature in an unfamiliar repository often requires tracing function calls across several files and modules.

During the Excalidraw evaluation, investigating the saving and image-loading workflows required following multiple functions and identifying relationships between different modules. Although text explanations provided useful information, the investigation remained largely dependent on manual source navigation.

**Target User**

Developers working with large or unfamiliar repositories, especially those investigating complex workflows or planning code changes.

**User Story**

As a developer exploring an unfamiliar codebase, I want to visualise how a feature moves between functions and files, so that I can understand its execution flow and identify where changes may be required.

**Proposed First Version**

Generate an interactive flow map for a selected function or feature.

The initial version should include:

- A node representing each identified function.
- Connections showing direct function calls.
- File names and function names for each node.
- Clickable nodes that open the corresponding source location.
- Expandable nodes to inspect callers and callees.
- Explicit indicators for unresolved or dynamic calls.

The first version should focus on direct function relationships. More advanced data-flow and change-impact analysis can be introduced later.

**Expected User Value**

- Reduces manual navigation across files.
- Makes complex workflows easier to understand.
- Helps developers identify relevant modules.
- Supports safer code-change planning.

**Success Metrics**

- Time required to trace a predefined workflow.
- Number of relevant functions and modules correctly identified.
- Reduction in missed dependencies during investigation tasks.
- User satisfaction compared with text-only explanations.

**Primary Risk**

Static analysis may not identify every dynamic call, indirect dependency, or runtime relationship.

The flow map must communicate its coverage limitations and must not imply that every connection has been discovered.

---

## 4. Additional Improvement Opportunities

### Opportunity 4: Verification Steps and Test Ideas

**Category:** Investigation support  
**Evidence Level:** Observed  
**Priority:** Next  
**Estimated Effort:** Medium

**Problem**

The evaluation involved repeated manual PowerShell searches to confirm function references, locate state updates, and verify Code0's explanations.

Although this helped establish whether findings were supported by the repository, it required additional effort outside the Code0 interface.

**Proposed Improvement**

Provide suggested verification actions alongside technical findings, including:

- Terminal search commands.
- Relevant files and functions to inspect.
- Suggested unit and integration tests.
- Expected observations for each verification step.

Commands should be presented for user review before execution.

**Expected Impact**

- Reduces the effort required to validate AI-generated findings.
- Makes investigations more actionable.
- Encourages independent verification.
- Helps developers move from explanations to practical investigation.

**Primary Risk**

Incorrect or overly broad verification commands could waste developer time.

Suggested commands should be relevant to the repository and clearly explain their expected purpose.

---

### Opportunity 5: Failure-Path Analysis

**Category:** Code reliability and debugging  
**Evidence Level:** Inferred  
**Priority:** Next  
**Estimated Effort:** Medium

**Problem**

Investigating image saving and loading raised questions about rejected asynchronous operations, missing files, retry behaviour, and incomplete status updates.

These investigations demonstrated the importance of understanding how software behaves when normal execution paths fail.

**Proposed Improvement**

Introduce a dedicated investigation mode that examines:

- Exception handling.
- Rejected promises.
- Missing or unavailable data.
- Retry mechanisms.
- Cleanup operations.
- Recovery behaviour.

**Expected Impact**

- Helps developers investigate reliability issues.
- Improves understanding of error-handling workflows.
- Makes potential failure paths easier to identify.
- Supports more systematic debugging.

**Primary Risk**

Static analysis may identify possible failure paths without establishing their actual runtime impact.

Code0 should distinguish potential issues from confirmed runtime failures.

---

### Opportunity 6: Setup and Provider Diagnostics

**Category:** Developer onboarding and configuration  
**Evidence Level:** Observed  
**Priority:** Next  
**Estimated Effort:** Low

**Problem**

Before successful use, the evaluation required installing GitHub Copilot CLI and completing GitHub CLI authentication.

Although these steps were completed, the setup process introduced additional work before the actual code investigation could begin.

**Proposed Improvement**

Provide a setup diagnostic panel that checks:

- Required CLI dependencies.
- Authentication status.
- AI provider connectivity.
- Configuration problems.
- Suggested corrective actions.

**Expected Impact**

- Reduces initial setup friction.
- Helps new users resolve configuration problems independently.
- Improves the onboarding experience.
- Reduces avoidable setup-related interruptions.

**Primary Risk**

Different providers may require different configuration and authentication workflows.

Diagnostics should clearly communicate provider-specific requirements.

---

### Opportunity 7: Investigation History and Export

**Category:** Investigation continuity and productivity  
**Evidence Level:** Inferred  
**Priority:** Later  
**Estimated Effort:** Medium

**Problem**

The evaluation involved several connected investigations. Their findings eventually had to be consolidated into a separate experience report.

Without a structured investigation history, developers may need to repeat earlier questions or manually organise useful findings.

**Proposed Improvement**

Provide a structured investigation history that preserves:

- Previous investigation prompts.
- Generated findings.
- Referenced source files.
- Verification results.
- Follow-up questions.

Allow users to export completed investigations in Markdown format.

**Expected Impact**

- Improves continuity across investigations.
- Reduces repeated work.
- Makes technical findings easier to organise and share.
- Supports documentation of complex investigations.

**Primary Risk**

Investigation history may contain sensitive source-code information.

Storage, access controls, and export behaviour should follow existing privacy and security requirements.

---

### Opportunity 8: Guided Investigation Templates

**Category:** Developer experience and onboarding  
**Evidence Level:** Hypothesis  
**Priority:** Later  
**Estimated Effort:** Low

**Problem**

Obtaining useful technical explanations required carefully structured prompts covering specific questions and expected evidence.

New users may need guidance when deciding how to investigate an unfamiliar feature.

**Proposed Improvement**

Introduce reusable investigation templates for common developer tasks:

- Repository exploration.
- Feature and workflow tracing.
- Bug investigation.
- Error-handling analysis.
- Dependency analysis.
- Code-change impact assessment.

**Expected Impact**

- Reduces the learning curve.
- Encourages more structured investigations.
- Helps new users formulate useful questions.
- Improves consistency across investigation tasks.

**Primary Risk**

Templates may restrict exploration if they are too rigid.

Users should be able to customise prompts and investigate beyond predefined workflows.

---

### Opportunity 9: Test-to-Code Traceability

**Category:** Code understanding and testing  
**Evidence Level:** Inferred  
**Priority:** Next  
**Estimated Effort:** Medium

**Problem**

When developers investigate an unfamiliar function, understanding its implementation is only one part of the task. They also need to identify which tests cover that function and what behaviours those tests validate.

Finding relevant tests manually can require searching across multiple test directories and understanding naming conventions.

**Proposed Improvement**

Code0 could connect important functions and behaviours to their related test files.

For a selected function, it could identify:

- Tests that directly exercise the function.
- Related integration tests.
- Important test cases and assertions.
- Behaviours that appear to lack direct test coverage.

**Expected Impact**

- Reduces time spent locating relevant tests.
- Helps developers understand expected behaviour.
- Supports safer code investigation and debugging.
- Makes it easier to identify areas requiring additional testing.

**Primary Risk**

Finding a related test does not prove that every execution path is covered or that the test is sufficient.

Code0 should communicate that identified tests are related evidence, not proof of complete test coverage.

---

### Opportunity 10: Duplicate and Alternative Implementation Detection

**Category:** Repository understanding and code navigation  
**Evidence Level:** Hypothesis  
**Priority:** Later  
**Estimated Effort:** High

**Problem**

Large repositories may contain similar functions, repeated logic or alternative implementations across different modules.

Developers unfamiliar with the architecture may struggle to determine whether two implementations serve different purposes or represent duplicated functionality.

**Proposed Improvement**

Code0 could identify potentially similar implementations and explain their differences.

For relevant functions, it could show:

- Similar function names and responsibilities.
- Differences in parameters and return values.
- Different callers and usage contexts.
- Whether implementations belong to separate application workflows.

**Expected Impact**

- Helps developers understand repeated logic.
- Supports codebase exploration.
- May reveal opportunities for refactoring.
- Reduces confusion when multiple implementations appear similar.

**Primary Risk**

Similarity does not automatically indicate duplication.

The feature should present candidates for developer review rather than recommend merging implementations without sufficient context.

---

## 5. Recommended Development Sequence

Based on the initial evaluation, the following sequence is recommended:

| Stage | Focus | Proposed Deliverable |
|---|---|---|
| Stage 1 | Transparency | Context Coverage Status |
| Stage 2 | Reliability and verification | Evidence-Backed Findings |
| Stage 3 | Code navigation | Cross-File Flow Map |
| Stage 4 | Investigation support | Verification Steps and Failure-Path Analysis |
| Stage 5 | Testing and quality understanding | Test-to-Code Traceability |
| Stage 6 | User experience improvements | Setup Diagnostics, History, and Templates |
| Stage 7 | Advanced repository understanding | Duplicate and Alternative Implementation Detection |

This sequence is intended to validate the core value of transparency and navigability before investing in a broader set of investigation features.

It represents a proposed prioritisation, not a confirmed engineering roadmap.

---

## 6. Validation Plan

The findings are based on one evaluator, one repository, and a limited set of investigation tasks. They should therefore be treated as initial product opportunities rather than established user-wide problems.

Before committing to implementation, the following validation activities are recommended.

### 6.1 Existing Capability Assessment

Review the current Code0 version to determine whether any proposed functionality already exists fully or partially.

### 6.2 Developer Interviews

Interview developers who regularly work with unfamiliar or large codebases.

Investigate how they:

- Verify AI-generated explanations.
- Trace dependencies.
- Understand repository coverage.
- Locate relevant tests.
- Investigate failure paths.

### 6.3 Prototype Testing

Develop lightweight prototypes for the three recommended opportunities:

- Context Coverage Status.
- Evidence-Backed Findings.
- Cross-File Flow Map.

### 6.4 Comparative Usability Testing

Ask developers to complete equivalent investigation tasks with and without the proposed features.

Measure:

- Task completion time.
- Accuracy of identified functions and dependencies.
- Number of missed findings.
- User confidence in the final explanation.
- Time required to verify important claims.

### 6.5 Engineering Feasibility Review

Discuss implementation complexity, technical dependencies, provider limitations, and potential performance costs with the engineering team.

### 6.6 Prioritisation Review

Update the opportunity matrix based on user demand, prototype results, and engineering feasibility.

---

## 7. Conclusion

The evaluation suggests that Code0 has an opportunity to strengthen its value beyond AI-assisted code explanation.

For developers working with unfamiliar repositories, the ability to understand where an answer comes from, verify its supporting evidence, and visualise relationships across files can be as important as receiving the explanation itself.

The three recommended opportunities address these needs from complementary perspectives:

- **Context Coverage Status** improves transparency.
- **Evidence-Backed Findings** improves verifiability.
- **Cross-File Flow Map** improves code navigation.

The additional opportunities address investigation efficiency, testing, debugging, onboarding, and repository understanding.

Together, these recommendations form a focused direction for making Code0 a more transparent, reliable, and practical codebase investigation tool.

The next step is to validate the highest-priority opportunities through developer research, technical feasibility assessment, and prototype testing.