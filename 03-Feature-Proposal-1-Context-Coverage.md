# Feature Proposal 1: Context Coverage Status

**Product:** Code0 (VS Code extension)  
**Category:** Repository transparency and code understanding  
**Status:** Proposed, not implemented  
**Priority:** High  
**Evidence Level:** Observed during repository evaluation

## 1. Executive Summary

Context Coverage Status helps developers understand what repository information Code0 used when generating an answer.

The feature provides a transparent record of the context available to an investigation, including repository indexing status, inspected files, relevant source ranges, and previously supplied context.

During the Excalidraw evaluation, Code0 indicated that the repository was not indexed while continuing to inspect and analyse individual source files. Although this demonstrated that direct file analysis could still take place, it was not immediately clear how much repository information was available to the analysis.

Context Coverage Status addresses this uncertainty by distinguishing repository indexing from the actual context used for an individual answer.

The objective is not to guarantee that an answer is complete or correct. It is to help developers understand the scope and limitations of the information behind it.

## 2. Problem Statement

When developers investigate an unfamiliar repository, they need to understand which files and source-code sections an AI assistant has considered.

A generated answer may appear comprehensive even when it is based on a limited number of files or incomplete repository context.

During the evaluation, Code0 reported that Excalidraw was not indexed but continued to inspect source files and answer questions about implementation behaviour.

This created three questions:

1. Was the repository indexed or was the analysis based on direct file inspection?
2. Which files and source-code sections were actually used to generate the answer?
3. Were any important context sources unavailable or omitted?

Without clear visibility into these details, developers may struggle to judge the scope of an explanation or identify where additional investigation is necessary.

**Problem Statement:** Developers need a reliable way to understand the repository context used by Code0 for each answer, including what was inspected, what was reused, and what could not be verified.

## 3. Proposed Solution

Introduce a Context Coverage panel associated with each generated Code0 answer.

The panel should distinguish between:

- Repository indexing status.
- Files and source ranges consulted for the current answer.
- Context supplied through earlier conversation turns.
- User-provided files and attachments.
- Context information that cannot be independently verified.

The feature should make context visibility available without interrupting the existing investigation workflow.

### 3.1 Repository Context Status

Display one of the following statuses:

| Status | Meaning |
|---|---|
| Indexed | Repository indexing is available and its status has been confirmed. |
| Partially Indexed | Only part of the repository is indexed or available. |
| Not Indexed | Repository indexing is not currently available. |
| Status Unavailable | The indexing state cannot be reliably determined. |

The status must describe repository indexing only. It must not be presented as evidence that every relevant file has been inspected.

### 3.2 Context Used for This Answer

Show the sources actually supplied to the model for the current answer, where the underlying provider exposes sufficient information.

Possible context categories include:

- Repository search results.
- Direct source-file content.
- Previously supplied conversation context.
- User-provided files or attachments.
- Unavailable or unverifiable context sources.

File names or search-result references alone must not be treated as proof that the corresponding file contents were supplied to the model.

### 3.3 Inspected Files and Source Ranges

For each confirmed source file, display:

- Repository-relative file path.
- Relevant line ranges, where available.
- Whether the complete file or only selected portions were supplied.
- Whether the source was newly consulted or reused from an earlier answer.
- Source freshness information, where available.

Developers should be able to open the corresponding source location directly from the panel.

### 3.4 Known Context Limitations

Where information is unavailable, display an explicit limitation.

For example:

"Some provider-side file access information is unavailable. The context shown may not represent every source considered during analysis."

The feature must never imply complete coverage when the underlying system cannot establish it.

## 4. Target Users

### Primary Users

- Developers exploring unfamiliar repositories.
- Developers joining existing software projects.
- Developers investigating complex application workflows.
- Developers using AI assistance for debugging and code understanding.

### Secondary Users

- Technical leads reviewing AI-generated explanations.
- Developers performing code reviews.
- Engineering teams evaluating AI-assisted development tools.

## 5. User Stories

| ID | User Story | Expected Outcome |
|---|---|---|
| US-01 | As a developer, I want to see repository indexing status so that I understand the available repository context. | Clear indexing information. |
| US-02 | As a developer, I want to see which files were used for an answer so that I can inspect the relevant implementation. | Visible source references. |
| US-03 | As a developer, I want to see relevant line ranges so that I can navigate directly to supporting code. | Faster source navigation. |
| US-04 | As a developer, I want to know when context is unavailable so that I do not assume the answer covers the entire repository. | Clear coverage limitations. |
| US-05 | As a developer, I want to distinguish newly inspected files from reused context so that I understand how follow-up answers were generated. | Transparent context history. |
| US-06 | As a developer, I want to know when a referenced source file has changed so that I can avoid treating outdated content as current. | Source freshness awareness. |

## 6. Proposed User Workflow

1. The developer opens a repository in VS Code.
2. The developer asks Code0 a question about a function, feature, or workflow.
3. Code0 generates its response using the available repository and conversation context.
4. A Context Coverage indicator appears alongside the answer.
5. The developer expands the indicator to inspect the context record.
6. The panel displays the repository indexing status and available source information.
7. The developer opens a referenced file or source range to verify the implementation.
8. If context information is incomplete, the panel displays the relevant limitation.

The context panel should remain optional so that developers can continue using Code0 without additional interaction.

## 7. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Display the confirmed repository indexing status. | Must Have |
| FR-02 | Associate a separate context record with each generated answer. | Must Have |
| FR-03 | Display source files supplied to the model when this information is available. | Must Have |
| FR-04 | Display source line ranges when reliable location information is available. | Must Have |
| FR-05 | Distinguish repository indexing from the context used for an individual answer. | Must Have |
| FR-06 | Identify unavailable or unverifiable context information. | Must Have |
| FR-07 | Provide navigation from source references to the corresponding editor location. | Should Have |
| FR-08 | Distinguish newly supplied context from context reused in follow-up answers. | Should Have |
| FR-09 | Identify whether a referenced source has changed since the answer was generated. | Should Have |
| FR-10 | Consolidate repeated source ranges in the displayed context panel. | Should Have |

## 8. Context Classification and Display Rules

The feature should distinguish between the following information sources:

| Context Source | Display Behaviour |
|---|---|
| Repository indexing | Show confirmed indexing status separately. |
| Direct file content | Show the file and available source ranges. |
| Search results | Identify them as search results, not complete file reads. |
| Earlier conversation context | Mark as reused context. |
| User-provided attachments | Identify them as user-provided sources. |
| Unavailable provider information | Display an explicit limitation. |

The interface should avoid combining different context types into a single misleading coverage percentage.

A numerical coverage score should not be introduced unless Code0 can define and validate a meaningful denominator for repository coverage.

## 9. Context Recording Rules

The context record must distinguish between:

- Files retrieved by the analysis system.
- File content actually supplied to the model.
- Context reused from an earlier conversation turn.
- User-provided files or attachments.
- Context sources that cannot be independently verified.

Only confirmed model-input content should be counted as content read for an answer.

If the underlying provider does not expose sufficient telemetry, Code0 must disclose that limitation rather than claim complete coverage.

## 10. Repeated and Partial Reads

When the same file is consulted multiple times:

- Consolidate overlapping line ranges in the user interface.
- Preserve the original read events in the underlying record.
- Display separate ranges when only portions of a file were supplied.
- Display "Full file" only when the complete file content was supplied.

This prevents partial source inspection from being presented as a complete file review.

## 11. Follow-up Investigations

Each generated answer must have its own context record.

If a follow-up uses context from an earlier answer, identify it as reused context rather than presenting it as a new file read.

This allows developers to distinguish newly inspected material from previously available information.

## 12. Source Freshness

The context record should retain the source file identity and, where feasible, a content version or hash from the time of analysis.

If the file subsequently changes or disappears, display an appropriate notice:

- Source unchanged.
- Source modified since analysis.
- Source unavailable.
- Source freshness unverifiable.

Opening a modified file should not imply that its current contents are identical to those used to generate the original answer.

## 13. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | Context information should be accessible without significantly interrupting the answer-generation workflow. |
| NFR-02 | The context panel should remain responsive when displaying multiple source files. |
| NFR-03 | Source references should support keyboard navigation. |
| NFR-04 | Information must not rely on colour alone to communicate status. |
| NFR-05 | The system should avoid storing unnecessary source-code content in context metadata. |
| NFR-06 | Context information should be associated with the correct answer and investigation. |
| NFR-07 | The interface should clearly communicate unavailable or incomplete telemetry. |

## 14. Wireframe Concept

The following is a conceptual layout, not an existing Code0 interface.

```text
--------------------------------------------------
Code0 Answer
--------------------------------------------------

The save workflow is