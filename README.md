# Code0: Product Management Challenge

A hands-on product evaluation of Code0, an AI-powered VS Code extension, using the Excalidraw open-source repository.

## Project Overview

This project evaluates Code0 from a product management perspective, focusing on its usefulness for developers exploring unfamiliar and complex codebases.

The evaluation involved seven practical investigations covering repository structure, application architecture, data persistence, image handling and error-handling workflows.

Based on these investigations, the project identifies product improvement opportunities and develops three detailed feature proposals, followed by a complete Product Requirements Document (PRD).

## Evaluation Objectives

- Understand Code0's existing capabilities through practical usage.
- Evaluate its usefulness for exploring an unfamiliar repository.
- Identify developer challenges and product improvement opportunities.
- Prioritise potential improvements based on impact and feasibility.
- Develop detailed feature proposals supported by evaluation findings.
- Create a complete PRD for one selected feature.

## Repository Evaluated

**Project:** Excalidraw  
**Repository:** https://github.com/excalidraw/excalidraw

Excalidraw was selected as the evaluation codebase because its application structure and cross-file workflows provide opportunities to investigate repository navigation, persistence and image handling.

## Key Evaluation Areas

1. Repository structure and entry points.
2. Local data-saving workflow.
3. Storage quota error handling.
4. Function dependencies and call sites.
5. Image-saving failure paths.
6. Image-loading workflow.
7. Potential improvements to error handling.

All proposed improvements are documented as recommendations rather than implemented Code0 functionality.

## Proposed Features

### 1. Context Coverage Status
Provides transparency into repository indexing status and the source context used to generate an answer.

### 2. Evidence-Backed Findings
Connects important technical claims to supporting source locations and communicates whether a claim is directly supported, inferred or requires runtime verification.

### 3. Cross-File Flow Map
Visualises relevant callers, callees and relationships across files to help developers understand execution paths.

## Project Deliverables

| File | Description |
|---|---|
| `01-Experience-Report.md` | Practical evaluation methodology, experiments and observations. |
| `02-Product-Improvement-Opportunities.md` | Ten product improvement opportunities with prioritisation. |
| `03-Feature-Proposal-1-Context-Coverage.md` | Detailed proposal for Context Coverage Status. |
| `04-Feature-Proposal-2-Evidence-Backed-Findings.md` | Detailed proposal for Evidence-Backed Findings. |
| `05-Feature-Proposal-3-Cross-File-Flow-Map.md` | Detailed proposal for Cross-File Flow Map. |
| `06-Product-Requirements-Document.md` | Complete PRD for Evidence-Backed Findings. |
| `07-Code0-Evaluation-Reflection.md` | Reflection on the evaluation, limitations and learnings. |

## Product Recommendation

Evidence-Backed Findings is recommended as the highest-priority feature.

The evaluation highlighted the importance of distinguishing directly observed source behaviour from interpretation and runtime-dependent conclusions.

Connecting technical claims to verifiable source evidence could improve transparency and reduce the effort developers spend independently checking AI-generated explanations.

## Evaluation Limitations

- The evaluation focused primarily on one repository.
- Findings are based on a limited set of practical investigations.
- Runtime behaviour was not established solely through source-code inspection.
- Proposed features have not been implemented or tested as Code0 product changes.
- Further validation with developers and additional repositories is recommended.

## Final Note

This project represents a practical product evaluation and proposal exercise. It aims to identify meaningful opportunities to improve AI-assisted code exploration through transparency, evidence reliability and architectural understanding.