# Feature Proposal 3: Cross-File Flow Map

**Product:** Code0 (VS Code extension)  
**Category:** Code navigation and architectural understanding  
**Status:** Proposed, not implemented  
**Priority:** High  
**Evidence level:** Inferred from repository evaluation

## 1. Summary

Cross-File Flow Map helps developers understand how a selected function connects to other parts of a codebase by showing who calls it, what it calls, and where those relationships occur.

The feature provides an interactive visual representation of function relationships across files. It distinguishes direct calls, indirect relationships involving wrappers or callbacks, and unresolved calls.

Its purpose is to reduce navigation effort when exploring unfamiliar codebases and investigating existing functionality.

The map supports code reading and debugging. It does not replace source-code inspection, existing VS Code navigation tools, or runtime debugging.

## 2. Problem Statement

Understanding a feature in a large codebase often requires tracing function calls across multiple files and modules.

During the Excalidraw evaluation, investigating image saving and loading required examining several files, including:

- `excalidraw-app/App.tsx`
- `excalidraw-app/data/LocalData.ts`
- `excalidraw-app/data/FileManager.ts`
- `excalidraw-app/data/localStorage.ts`
- `packages/excalidraw/components/App.tsx`
- `packages/element/src/image.ts`
- `packages/element/src/renderElement.ts`

Code0 could explain these relationships, but independently checking the explanation required navigating between files and following the relevant source code manually.

This creates several challenges:

1. Developers can lose track of execution paths across multiple files.
2. Important dependencies or callback relationships may be overlooked.
3. Repeated file navigation increases investigation time.
4. Direct function calls can be confused with indirect architectural relationships.
5. Developers may struggle to understand how individual modules contribute to a larger workflow.

The evaluation did not establish that Code0 currently handles these tasks poorly. The opportunity is inferred from the investigation process and requires validation through developer interviews and prototype testing.

### Primary User

A developer unfamiliar with a repository who needs to understand how a particular feature works across multiple files.

### Secondary Users

- Developers investigating unexpected behaviour in existing functionality.
- Students and junior developers learning how larger codebases are structured.

## 3. Product Differentiation

VS Code already provides a Call Hierarchy view for supported languages. Therefore, introducing another navigation interface is justified only if it provides meaningful additional value.

Cross-File Flow Map should investigate three potential differentiators:

1. **Combined relationship view:** Display callers and callees together, grouped by file and module.
2. **Indirect relationship tracing:** Represent relationships passing through identifiable wrappers and callbacks, with the mechanism clearly labelled.
3. **Code0 integration:** Connect the visual map to Code0's explanations of the selected function and its relationships.

The prototype must compare the proposed experience against existing VS Code Call Hierarchy combined with Code0's current explanations.

If the proposed map does not provide measurable additional value, improving Code0's integration with existing Call Hierarchy functionality may be the more practical solution.

## 4. User Stories and Scope

| ID | User Story | Expected Outcome |
|---|---|---|
| US-01 | As a developer, I want to generate a map for a selected function. | I can understand its immediate relationships. |
| US-02 | As a developer, I want to see its callers and callees together. | I can understand where execution originates and continues. |
| US-03 | As a developer, I want to open a function definition or call site. | I can verify the displayed relationship. |
| US-04 | As a developer, I want to identify uncertain relationships. | I do not mistake incomplete analysis for a complete execution path. |
| US-05 | As a developer, I want to expand one node at a time. | I can investigate relevant relationships without overwhelming the interface. |

### MVP Scope

The initial release should support:

- One selected function at a time.
- TypeScript and JavaScript.
- Identifiable direct callers and callees.
- Supported wrapper and callback relationships.
- Selective node expansion.
- Source navigation.
- Relationship classification.
- Clear unresolved-call indicators.

### Out of Scope

The initial release will not include:

- Runtime execution tracing.
- Complete data-flow analysis.
- Repository-wide architectural diagrams.
- Support for every programming language.
- Automatic source-code modifications.
- Guaranteed reconstruction of every possible execution path.

## 5. Proposed Feature Behaviour

### 5.1 Generate a Flow Map

The developer selects a function or symbol in VS Code and chooses:

**Code0 → Show Flow Map**

The extension analyses available source relationships and displays an interactive map centred on the selected function.

The initial view should show one level of callers and callees.

### 5.2 Display Function Relationships

Each node represents a function or symbol.

Each connection represents an identified relationship between functions.

The map should display:

- Function name.
- File path.
- Relevant line number.
- Relationship type.
- Source navigation action.

### 5.3 Relationship Classification

The feature should distinguish the following relationship types:

| Type | Meaning | Visual Representation |
|---|---|---|
| Direct | The call target is resolved from source code. | Solid line |
| Wrapper | A call passes through an identifiable wrapper or higher-order function. | Dashed line labelled Wrapper |
| Callback | A function is passed or registered and invoked later through an identifiable callback mechanism. | Dashed line labelled Callback |
| Unresolved | A call exists, but its target cannot be reliably determined. | Line ending with a question mark |

Wrapper and Callback relationships may be grouped under **Indirect** in the visual interface while retaining their specific mechanism in the relationship details.

The distinction is important because a direct call and a callback relationship represent different execution mechanisms.

### 5.4 Expand Relationships

Developers can expand individual nodes to explore additional callers or callees.

Expansion should be user-controlled and limited to one additional level per action.

The interface should avoid generating an unnecessarily large graph.

### 5.5 Navigate to Source Code

- Selecting a node opens the corresponding function definition.
- Selecting a relationship opens its call site when available.
- Relationship details should identify the supporting source locations.

### 5.6 Communicate Analysis Limitations

Static source analysis cannot reliably identify every possible runtime relationship.

Examples include:

- Dynamically generated function calls.
- Reflection and runtime dispatch.
- Event-driven execution.
- Dependency injection.
- External library behaviour.
- Relationships resolved only during runtime.

The interface must display the following notice:

**"Built from source code. Some runtime calls may be missing."**

The map must not imply that it represents every possible execution path.

## 6. Worked Example: `LocalData.save()`

The following example is based on the Excalidraw repository at commit `0d01218`, dated 15 December 2026.

It represents the expected output of the proposed feature based on manual source investigation. It is not an output generated by Code0.

```text
App.tsx
onChange()                                      :735
   |
   | Direct
   v
LocalData.ts
LocalData.save()                                :144
   |
   | Indirect: debounce wrapper
   v
LocalData.ts
_save callback                                  :125
   |
   |-------------------------------|
   |                               |
   v                               v
saveDataStateToLocalStorage()   FileManager.saveFiles()
LocalData.ts:73                 FileManager.ts:92
                                    |
                                    | Indirect:
                                    | constructor-injected callback
                                    v
                                saveFiles callback
                                LocalData.ts:211

   Indirect: callback parameter
   ------------------------------------>
   onFilesSaved
   App.tsx:735
```

### Why This Example Matters

The example demonstrates why relationship classification is important.

A map that identifies only direct function calls may fail to represent the complete local-save workflow because some relationships pass through wrappers and callbacks.

The feature should make these mechanisms visible without incorrectly presenting every relationship as a direct call.

### False-Relationship Validation

The collaboration-related `saveFiles()` method in `collab/Portal.tsx` must not appear as part of this local-save execution path merely because it shares the same method name.

The analysis must distinguish symbols using their actual definitions, references and available type information rather than matching names alone.

### Source Verification Requirement

Before using this example as a formal validation case:

1. Verify every function against commit `0d01218`.
2. Confirm all file paths and line numbers.
3. Verify each direct relationship against its source call.
4. Verify each indirect relationship through its wrapper or callback mechanism.
5. Confirm that the collaboration-related method is excluded for the correct reason.

The repository revision should be recorded with the test case so that future source changes do not silently invalidate the references.

## 7. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Generate a flow map for a selected function or symbol. | Must |
| FR-02 | Display direct callers and callees with file paths and line numbers. | Must |
| FR-03 | Allow navigation to function definitions and call sites. | Must |
| FR-04 | Classify relationships as direct, wrapper, callback or unresolved. | Must |
| FR-05 | Support selective expansion of individual nodes. | Must |
| FR-06 | Identify supported wrapper and callback relationships. | Should |
| FR-07 | Limit visible nodes and indicate how many relationships are hidden. | Should |
| FR-08 | Mark the map as outdated when relevant source files change. | Should |
| FR-09 | Provide a list view containing the same relationship information. | Should |
| FR-10 | Display an understandable message for unsupported languages or failed analysis. | Must |

## 8. Non-Functional Requirements

### Performance

- The feature should analyse code on demand.
- Previously analysed results should be cached where practical.
- Large graphs should be expanded progressively.
- A load-time target should be established after measuring baseline performance.

### Accuracy

- Relationship information must come from source analysis rather than model-generated descriptions.
- Direct relationships must be supported by identifiable source evidence.
- Indirect relationships must identify the mechanism through which they were established.
- Unresolved relationships must not be silently presented as confirmed.

### Usability

- The graph should remain understandable for developers unfamiliar with the repository.
- Nodes and connections should have meaningful labels.
- Source navigation should require minimal interaction.
- A list view should provide an alternative to the graphical representation.

### Accessibility

- Graph controls should support keyboard navigation.
- Relationship types must not rely on colour alone.
- The list view should be usable with screen readers.
- Labels and tooltips should communicate relationship types clearly.

### Privacy

- The feature should respect existing workspace and repository access restrictions.
- It should not transmit more source code to external services than Code0's existing disclosed behaviour and permissions allow.

## 9. User Journey

1. Developer opens a repository in VS Code.
2. Developer navigates to a relevant function.
3. Developer selects the function.
4. Developer chooses **Code0 → Show Flow Map**.
5. Code0 analyses available source relationships.
6. The map displays identified callers and callees.
7. Developer examines relationship labels.
8. Developer expands relevant nodes.
9. Developer opens source definitions or call sites.
10. Developer continues investigating the feature with a clearer understanding of its relationships.

## 10. Acceptance Criteria

The feature is ready for initial release when:

1. A developer can generate a flow map for a supported function.
2. Every relationship shown as Direct matches a manually verified call in the agreed test set.
3. Every displayed relationship provides the correct source location where available.
4. Selecting a node opens the correct function definition.
5. Developers can expand nodes selectively.
6. Calls that cannot be resolved are identified as Unresolved where detected, rather than silently presented as confirmed relationships.
7. Every indirect relationship identifies its mechanism, such as a wrapper, callback parameter or constructor-injected callback.
8. The `LocalData.save()` validation example reaches the relevant IndexedDB persistence operation and excludes the unrelated collaboration execution path.
9. Unsupported languages and failed analysis produce clear messages.
10. The feature does not modify repository files.
11. The interface communicates that static source analysis may not capture all runtime relationships.

## 11. Success Measures

The prototype should be evaluated against the existing workflow using VS Code Call Hierarchy and Code0's current explanations.

The following are proposed targets, not established product results.

| Measure | Proposed Target |
|---|---|
| Reduction in time required to trace a predefined workflow | 25% faster |
| Participants identifying correct callers and callees | At least 85% |
| Correctness of displayed direct relationships | At least 95% |
| Correctness of displayed indirect relationships | At least 90% |
| Known relationships identified against a manually verified list | At least 80% |

The final measure is particularly important.

A map can display a small number of highly accurate relationships while still missing a substantial part of the workflow. Measuring coverage alongside accuracy helps identify this limitation.

Evaluation should use multiple repositories and manually verified reference relationships.

## 12. Risks and Mitigation

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Missing relationships | Developers may overlook important parts of a workflow. | Communicate analysis limitations and measure relationship coverage. |
| False relationships from matching function names | Incorrect execution paths may be displayed. | Resolve relationships using symbol identity, definitions and type information rather than names alone. |
| Limited improvement over Call Hierarchy | The feature may duplicate existing VS Code functionality. | Compare the prototype against existing tools before implementation. |
| Large and unreadable graphs | Developers may struggle to understand the map. | Use selective expansion and node limits. |
| Slow analysis on large repositories | Investigation becomes less efficient. | Analyse on demand and cache results where feasible. |
| Incorrect indirect relationship classification | Developers may misunderstand execution behaviour. | Display the supporting mechanism and source evidence. |

## 13. Technical Feasibility

The proposed feature requires investigation into how Code0 can obtain reliable source relationships.

### Potential Approach 1: Language Server Protocol

Use available language-server capabilities to identify symbols, definitions and references.

**Advantages:**
- Integrates with existing VS Code capabilities.
- Provides source locations.
- Reduces the need to implement language-specific parsing from scratch.

**Limitations:**
- Results depend on language-server support and project configuration.
- Symbol references alone may not resolve all callback or runtime relationships.

### Potential Approach 2: Static Analysis

Use TypeScript/JavaScript parsing and analysis tools to identify function definitions, call expressions and supported callback relationships.

**Advantages:**
- Provides structured source relationships.
- Offers greater control over relationship classification.

**Limitations:**
- Dynamic dispatch and runtime behaviour may remain unresolved.
- More complex analysis increases engineering effort.

### Potential Approach 3: Hybrid Approach

Combine language-server information with static source analysis.

This may provide a practical balance between editor integration and more detailed relationship detection.

However, it is a candidate for technical discovery, not a confirmed implementation decision.

### Technical Discovery Tasks

Before implementation, engineering should evaluate:

1. Existing VS Code symbol and Call Hierarchy APIs.
2. Availability of TypeScript/JavaScript call relationships.
3. Feasibility of tracing common wrappers and callbacks.
4. Accuracy of symbol resolution across modules.
5. Graph rendering and interaction options.
6. Performance on representative repositories.
7. How analysis results can be invalidated when source files change.

## 14. Implementation Plan

| Phase | Work | Exit Condition |
|---|---|---|
| 1. Discovery | Evaluate VS Code Call Hierarchy and TypeScript analysis using the worked example. | Supported and unsupported relationships are understood. |
| 2. Prototype | Build graph and list views and test them with developers. | Prototype demonstrates a clear benefit over existing tools. |
| 3. Development | Implement expansion, source navigation, relationship labels and error handling. | Functional and accuracy requirements are satisfied. |
| 4. Evaluation | Test across multiple repositories and compare against manually verified relationships. | Performance, accuracy and usability targets are assessed. |
| 5. Release Decision | Review evidence and engineering feasibility. | Decision to ship, revise or stop. |

## 15. Dependencies

The feature may depend on:

- VS Code extension APIs.
- TypeScript/JavaScript language analysis capabilities.
- Access to repository source files.
- A graph visualisation component.
- Source-location navigation.
- Relationship validation.
- Caching and source-change detection.

The exact implementation dependencies should be established during technical discovery.

## 16. Recommendation

Proceed with technical discovery and prototype validation only.

Cross-File Flow Map addresses a plausible developer need identified during the Excalidraw repository evaluation. It could make cross-file relationships easier to understand and verify.

However, the evidence is currently inferred rather than established through user research. The engineering effort is also higher than that of the other two proposed features.

The feature should therefore follow Context Coverage Status and Evidence-Backed Findings unless developer interviews or prototype testing reveal strong demand.

**Recommended MVP:** An interactive TypeScript/JavaScript relationship map showing identifiable direct callers and callees, supported wrapper and callback relationships, source navigation and explicit unresolved-call indicators.

**Fallback:** If the prototype does not demonstrate meaningful improvement over VS Code Call Hierarchy, prioritise better integration with existing navigation tools rather than developing a separate graph system.