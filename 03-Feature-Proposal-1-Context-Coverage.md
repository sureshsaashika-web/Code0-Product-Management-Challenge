# Feature Proposal 1: Context Coverage Status

**Product:** Code0 (VS Code extension)  
**Category:** Context transparency and answer traceability  
**Status:** Proposed, not implemented  
**Priority:** High  
**Evidence level:** Observed during repository evaluation

## 1. Executive Summary

Context Coverage Status helps developers understand what information Code0 used when generating an answer.

For each response, Code0 would display the repository indexing state, the files and source ranges actually supplied to the model, and any known limitations in the available context.

The purpose is to make the investigation process more transparent. Developers should be able to distinguish between information Code0 actually inspected and information it may have inferred.

The feature does not claim that an answer is complete or correct. It explains the context behind the answer so developers can verify it independently.

## 2. Problem Statement

During the evaluation of Code0 using the Excalidraw repository, Code0 indicated that the repository was not indexed in some investigations while still inspecting individual source files and producing explanations.

This created uncertainty about the scope of the available context.

A developer reading an answer may not know:

- Whether the repository was fully indexed.
- Which files were actually inspected.
- Whether the answer used complete files or selected ranges.
- Whether earlier investigation context was reused.
- Whether important files or dependencies were not examined.
- Whether an answer represents a complete repository-level explanation or a limited investigation.

Without this information, developers must spend additional time determining what Code0 actually examined before deciding how much to rely on its explanation.

The evaluation demonstrated a transparency problem, not proof that Code0 produced incorrect answers.

## 3. Proposed Solution

Introduce a collapsible **Context Coverage** panel beneath each Code0 answer.

The panel would display three categories of information:

1. **Repository indexing status:** The indexing state available to Code0.
2. **Context used for this answer:** Files, source ranges, and other context actually supplied to the model.
3. **Known limitations:** Relevant gaps or unavailable information that Code0 can reliably identify.

The panel should distinguish actual model context from information that was merely discovered, mentioned, or available elsewhere in the repository.

A permanent clarification should communicate:

> Context Coverage shows what information was available to generate this answer. It does not establish that the answer is complete or correct.

## 4. Target Users

### Primary users

- Developers exploring unfamiliar repositories.
- Engineers investigating bugs across multiple files.
- Developers working with large or complex codebases.
- Contributors reviewing unfamiliar open-source projects.

### Secondary users

- Technical leads reviewing AI-assisted investigations.
- Engineering teams evaluating AI coding tools.
- Developers validating explanations before modifying code.

## 5. User Stories

**US-01: Understand repository indexing**

As a developer, I want to see the repository indexing status so that I understand the extent of the repository information available to Code0.

**US-02: Identify files used**

As a developer, I want to see which files and source ranges contributed to an answer so that I can independently inspect the relevant implementation.

**US-03: Understand context limitations**

As a developer, I want to see known context gaps so that I do not mistake a limited investigation for a complete repository analysis.

**US-04: Navigate to source**

As a developer, I want to open a referenced file directly from the context panel so that I can verify the explanation without manually searching for the file.

**US-05: Understand reused context**

As a developer, I want to know when an answer uses information from an earlier investigation so that I can distinguish newly inspected information from previously available context.

## 6. Proposed User Workflow

1. The developer asks Code0 a question about the repository.
2. Code0 performs its investigation using the available indexing and source-access mechanisms.
3. Code0 generates its answer.
4. The Context Coverage panel appears beneath the answer.
5. The developer expands the panel to inspect repository status and the context used.
6. The developer selects a referenced file to open it in VS Code.
7. The developer independently verifies the relevant implementation.

The panel should remain secondary to the answer. It should not interrupt the developer's normal workflow.

## 7. Functional Requirements

### FR-01: Display repository indexing status

Code0 must display the indexing state when reliable status information is available.

Supported states:

- **Indexed:** The repository indexing process reports completion.
- **Partially Indexed:** The indexing process reports that only part of the repository is indexed.
- **Not Indexed:** No completed repository index is available.
- **Status Unavailable:** Code0 cannot reliably determine the indexing state.

The interface must not infer successful indexing merely because files were inspected directly.

### FR-02: Display context used for the answer

Code0 must identify the source material actually supplied to the model for the current answer.

Where available, this includes:

- File paths.
- Source line ranges.
- Repository search results supplied to the model.
- Direct file content supplied to the model.
- Relevant information reused from earlier turns.
- User-provided attachments or code snippets.

The interface must distinguish between information supplied to the model and information that was merely discovered or available.

### FR-03: Provide source navigation

Users must be able to select a referenced file and open it in VS Code.

Where supported, navigation should position the editor at the relevant source range.

If a file is unavailable, moved, or deleted, Code0 must communicate that condition rather than presenting a broken reference as valid.

### FR-04: Identify known context gaps

Code0 should display relevant limitations when it has reliable information about them.

Examples include:

- A referenced file could not be accessed.
- Only part of a file was inspected.
- Repository indexing was incomplete.
- A dependency was mentioned but not examined.
- The investigation did not include runtime execution.

Code0 must not invent missing files or claim that a component was not examined unless the available investigation records support that statement.

### FR-05: Distinguish current and reused context

The panel must distinguish information inspected during the current investigation from information reused from earlier conversation turns.

This distinction helps developers understand whether a follow-up answer involved new source inspection.

### FR-06: Support partial file reads

When only part of a file was supplied to the model, Code0 must show the available source range rather than implying that the entire file was inspected.

### FR-07: Show unavailable tracking information

If Code0 cannot reliably record the context used by the model, it must display an appropriate unavailable status.

It must not silently present incomplete tracking information as a complete record.

### FR-08: Keep the answer independently accessible

Context Coverage must not prevent users from reading, copying, or navigating the main answer.

The feature should remain optional and collapsible.

### FR-09: Update context information for follow-up answers

Each answer must have its own context record.

When a follow-up answer reuses earlier context, the panel must identify that context as reused rather than presenting it as newly inspected material.

### FR-10: Preserve source references

Where technically feasible, source references should retain repository identity, file path, source range, and revision information.

This helps Code0 identify when a previously referenced source has changed.

## 8. Context Classification and Display Rules

The feature should classify context into clear categories.

| Context category | Meaning |
|---|---|
| Direct File Read | File content supplied to the model |
| Partial File Read | Only selected ranges supplied |
| Repository Search Result | Search output supplied to the model |
| Earlier Conversation Context | Information reused from a previous turn |
| User-Provided Context | Code, text, or files provided by the user |
| Unavailable | Tracking information cannot be reliably established |

A file name appearing in a search result must not automatically be classified as a direct file read.

Similarly, a file being present in the repository does not mean Code0 used its contents.

## 9. Context Recording Rules

Context recording should capture the actual model-input boundary wherever the provider integration permits it.

The system should record:

- The current answer identifier.
- Repository identity.
- Source file path.
- Source range, where available.
- Context category.
- Whether the context was newly inspected or reused.
- Source revision information, where available.

The system should distinguish between:

1. Files discovered during investigation.
2. Files opened or inspected by the investigation process.
3. Content actually supplied to the model.

Only the third category should be represented as confirmed model context.

If provider telemetry does not expose the complete context supplied to the model, Code0 must disclose that limitation.

## 10. Repeated and Partial Reads

Repeated reads of the same file should not create unnecessary duplicate entries in the main display.

Code0 should:

- Consolidate repeated references to the same file.
- Preserve distinct source ranges.
- Show overlapping ranges without incorrectly implying that the entire file was inspected.
- Allow users to expand a file entry to inspect individual read events when available.

This provides a readable overview without losing useful investigation detail.

## 11. Follow-up Investigations

Each answer should have an independent context record.

For example:

- Answer 1 may use `LocalData.ts`.
- Answer 2 may reuse information from `LocalData.ts` and newly inspect `FileManager.ts`.
- Answer 3 may inspect an additional file.

The interface should distinguish these cases.

This prevents the panel from giving users the impression that every follow-up answer performed a completely new repository investigation.

## 12. Source Freshness

A source reference may become outdated when the repository changes.

Where feasible, Code0 should associate references with a repository revision or commit identifier.

The interface should distinguish:

- **Current:** The referenced source matches the recorded revision.
- **Changed:** The source has changed since it was inspected.
- **Unavailable:** The file can no longer be accessed.
- **Unverified:** Code0 cannot establish whether the source is unchanged.

Code0 should not silently present an outdated source range as if it were guaranteed to match the current file.

## 13. Non-Functional Requirements

**NFR-01: Performance**

Displaying Context Coverage should not introduce noticeable delays to the primary answer experience.

**NFR-02: Accuracy**

Context records must reflect the information actually supplied to the model, within the limits of available provider telemetry.

**NFR-03: Transparency**

Unknown or unavailable information must be explicitly identified.

**NFR-04: Usability**

The panel should be concise, readable, and easy to expand or collapse.

**NFR-05: Accessibility**

The interface must support keyboard navigation and screen readers.

Information must not depend on colour alone.

**NFR-06: Privacy**

The feature should record only the metadata required to explain context usage.

It should not unnecessarily duplicate or retain source-code contents.

**NFR-07: Reliability**

A failure in context tracking must not prevent Code0 from presenting its primary answer.

## 14. Conceptual Interface Wireframe

```text
--------------------------------------------------
Code0 Answer
--------------------------------------------------

The save workflow begins in App.tsx and continues
through LocalData.ts before image data is persisted.

[Open Source] [Copy Answer]

--------------------------------------------------
Context Coverage                         [Expand]
--------------------------------------------------

Repository Index: Not Indexed

Context Used for This Answer:

  Direct File Reads
    ✓ excalidraw-app/App.tsx
      Lines 720-750

    ✓ excalidraw-app/data/LocalData.ts
      Lines 120-165

    ✓ excalidraw-app/data/FileManager.ts
      Lines 80-110

  Earlier Conversation Context
    ✓ Previous investigation details

Known Limitations:
  ! Runtime behaviour was not tested.

Note:
Context coverage does not establish answer
completeness or correctness.

--------------------------------------------------
```

This is a conceptual wireframe, not an existing Code0 interface.

## 15. Acceptance Criteria

**AC-01:** The panel displays one of the supported repository indexing states when reliable status information is available.

**AC-02:** Files whose contents were supplied to the model are listed as direct file reads.

**AC-03:** Search results and file names alone are not incorrectly represented as direct file reads.

**AC-04:** Partial file reads display the relevant source ranges.

**AC-05:** Users can navigate from a source reference to the corresponding file in VS Code.

**AC-06:** Unavailable or changed source references are clearly identified.

**AC-07:** Known investigation limitations are displayed only when supported by available records.

**AC-08:** Context reused from earlier conversation turns is distinguishable from newly inspected context.

**AC-09:** Repeated reads are consolidated without losing distinct source ranges.

**AC-10:** Each follow-up answer has its own context record.

**AC-11:** When context tracking is unavailable, Code0 communicates this instead of displaying misleading completeness information.

**AC-12:** A failure in context tracking does not prevent the primary answer from being displayed.

## 16. Success Metrics

The feature should be evaluated through usability testing and controlled comparisons.

| Metric | Proposed target |
|---|---:|
| Developers correctly identify files used in an answer | At least 90% |
| Developers correctly understand indexing status | At least 85% |
| Reduction in time spent locating relevant source files | At least 20% |
| Developers who find context information useful | At least 80% |
| Incorrect claims of complete context | No increase compared with baseline |

These are proposed targets, not measured results.

Evaluation should include developers working with unfamiliar repositories and multi-file investigations.

## 17. Risks and Mitigations

### Risk 1: Incomplete context tracking

Provider integrations may not expose every file or source range supplied to the model.

**Mitigation:** Clearly identify unavailable tracking information and avoid presenting incomplete records as exhaustive.

### Risk 2: False confidence

Users may interpret a detailed context panel as proof that an answer is correct.

**Mitigation:** Display a persistent explanation that context coverage does not establish correctness.

### Risk 3: Excessive interface complexity

A long list of source references may distract developers.

**Mitigation:** Keep the panel collapsed by default and consolidate repeated references.

### Risk 4: Outdated source references

Files may change after an investigation.

**Mitigation:** Associate references with repository revisions where feasible and indicate when a source has changed.

### Risk 5: Additional processing overhead

Recording and displaying context information may increase processing time.

**Mitigation:** Use lightweight metadata and measure overhead during prototype evaluation.

## 18. Implementation Approach

### Phase 1: Discovery

- Identify the information available from Code0's existing provider integrations.
- Determine whether actual model-input context can be recorded.
- Identify which source references and line ranges can be captured reliably.
- Document limitations in provider-level tracking.

### Phase 2: Prototype

- Develop a basic Context Coverage panel.
- Display repository indexing status.
- Display confirmed file references and source ranges.
- Test the interface with multi-file investigations.

### Phase 3: Development

- Implement context-record generation.
- Integrate source navigation.
- Add partial-read and reused-context handling.
- Add unavailable and outdated source states.
- Implement accessibility and privacy requirements.

### Phase 4: Evaluation

- Test across repositories of different sizes.
- Compare source-verification time with and without the panel.
- Measure context identification accuracy.
- Gather developer feedback.
- Refine the interface based on findings.

## 19. Dependencies

The feature depends on:

- Code0's repository indexing status information.
- Provider integration and model-input tracking capabilities.
- Source file and line-range metadata.
- VS Code editor navigation APIs.
- Repository revision information, where available.

The accuracy of the feature depends on the completeness of these underlying capabilities.

## 20. Revised Discovery Exit Condition

Before full implementation, the product team must establish whether Code0 can reliably distinguish:

1. Files discovered during an investigation.
2. Files inspected by the investigation process.
3. Content actually supplied to the model.

A prototype should be tested against manually recorded investigation traces.

If the provider integration cannot expose actual model-input context, the feature should launch with a narrower scope and explicitly label its limitations.

Repository indexing status and confirmed source references may still provide value independently.

## 21. Final Recommendation

Context Coverage Status should be prioritised as a high-value transparency improvement.

The Excalidraw evaluation demonstrated that developers can receive useful explanations while remaining uncertain about the scope of the repository context behind them.

Making that context visible would help developers navigate source files, verify explanations, and understand investigation limitations.

The feature should be developed with a strict distinction between information discovered, information inspected, and information actually supplied to the model.

Its primary value is not to make Code0 appear more confident. It is to help developers make better-informed decisions about the explanations they receive.