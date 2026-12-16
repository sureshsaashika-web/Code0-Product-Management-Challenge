# Code0 Evaluation Reflection

**Product:** Code0  
**Product Category:** AI-powered VS Code Extension  
**Repository Evaluated:** Excalidraw  
**Evaluation Type:** Hands-on Product Evaluation  
**Status:** Completed

## 1. Overall Experience

Evaluating Code0 using the Excalidraw repository provided an opportunity to understand how an AI-powered coding assistant supports developers working with an unfamiliar codebase.

The evaluation involved seven investigations covering repository structure, application entry points, local data persistence, image-saving behaviour, error handling and cross-file execution paths.

Code0 helped identify relevant files, explain relationships between components and guide investigations into specific implementation details.

The experience demonstrated the value of AI-assisted code exploration, particularly when a developer needs to understand how different parts of a large application work together.

## 2. What Worked Well

### 2.1 Repository Exploration

Code0 helped identify the major packages, application folders, technologies and important entry points in Excalidraw.

This provided an initial understanding of the repository without requiring manual inspection of every folder.

### 2.2 Cross-File Investigation

Code0 helped trace workflows across files such as:

- `excalidraw-app/App.tsx`
- `excalidraw-app/data/LocalData.ts`
- `excalidraw-app/data/FileManager.ts`
- `excalidraw-app/data/localStorage.ts`
- `packages/excalidraw/components/App.tsx`

This was particularly useful when investigating image persistence and loading behaviour.

### 2.3 Error-Handling Analysis

The evaluation explored storage quota handling, failed image persistence and image retrieval errors.

Code0 helped identify relevant error-handling paths and code locations that could be examined further.

### 2.4 Investigation Guidance

Code0 provided useful starting points for deeper investigation. Instead of relying entirely on broad repository searches, the evaluation could progressively focus on specific functions and their relationships.

## 3. Limitations Observed

### 3.1 Context Transparency

During the evaluation, Code0 indicated that the repository was not indexed while still inspecting individual source files.

This created uncertainty about the distinction between repository indexing and the actual source context used to generate an answer.

### 3.2 Manual Evidence Verification

Important technical explanations required independent verification.

The evaluation involved opening source files, examining function implementations and checking whether the cited code supported the explanation.

This highlighted an opportunity to make source evidence more accessible within Code0.

### 3.3 Understanding Relationships Between Files

Although Code0 helped trace workflows, understanding the complete relationship between callers, callbacks and dependent functions still required manual investigation.

A visual representation of these relationships could make complex workflows easier to understand.

### 3.4 Runtime Behaviour

Source-code inspection can identify possible failure paths, but it cannot independently establish every runtime outcome.

Some findings therefore require testing or execution in the actual application environment.

## 4. Key Learnings

The evaluation produced five important product insights:

1. Repository exploration is more useful when developers can understand exactly which source files informed an answer.
2. Technical explanations become easier to trust when important claims are connected to relevant source locations.
3. Direct observations, interpretations and runtime-dependent conclusions should be communicated differently.
4. Cross-file relationships are important when understanding large applications.
5. AI-generated explanations should support independent verification rather than replace it.

## 5. Connection Between Findings and Proposed Features

| Evaluation Finding | Proposed Feature | Intended Improvement |
|---|---|---|
| Uncertainty about indexing status and source context | Context Coverage Status | Clarify what information informed an answer. |
| Manual verification of technical claims | Evidence-Backed Findings | Connect claims to supporting source code. |
| Difficulty understanding relationships across files | Cross-File Flow Map | Visualise relevant callers, callees and relationships. |

These proposals are based on the evaluation. They are recommendations, not claims about implemented Code0 functionality.

## 6. What Could Be Improved in the Evaluation

The evaluation was primarily based on one repository and a limited number of investigation tasks.

Further validation should include:

- Testing Code0 with additional repositories.
- Comparing results across different programming languages.
- Evaluating different levels of repository complexity.
- Comparing investigation time with and without Code0.
- Collecting feedback from developers with different experience levels.
- Repeating investigations to assess answer consistency.

These activities would help establish whether the identified opportunities represent broader developer needs.

## 7. Final Reflection

The evaluation changed how I approached AI-powered developer tools.

A coding assistant should not only provide explanations. It should also help developers understand the source of those explanations, identify uncertainty and independently verify important technical claims.

Code0 demonstrated useful capabilities for navigating an unfamiliar codebase. The evaluation also revealed opportunities to improve transparency, evidence reliability and architectural understanding.

The three proposed features address these opportunities from complementary perspectives:

- Context Coverage Status focuses on answer transparency.
- Evidence-Backed Findings focuses on evidence reliability.
- Cross-File Flow Map focuses on architectural understanding.

Together, these improvements could make Code0 a more transparent and dependable companion for developers exploring unfamiliar software projects.

**Evaluation Conclusion:** Code0 provides a useful foundation for AI-assisted code exploration. Improving evidence transparency and cross-file understanding could further strengthen its value to developers.