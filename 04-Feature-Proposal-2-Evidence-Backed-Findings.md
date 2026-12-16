### Additional Technical and Product Requirements

#### 5.1 Source Reference Integrity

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

#### 5.2 Independent Support Validation

The support-validation process should evaluate each claim against its associated source evidence.

The validation result should use four internal outcomes:

| Result | Meaning |
|---|---|
| Supported | Evidence directly supports the claim. |
| Partially Supported | Evidence supports only part of the claim. |
| Not Supported | Evidence does not establish the claim. |
| Unable to Determine | Available evidence is insufficient for a reliable decision. |

Only claims passing the required validation threshold should receive the Seen in code label.

Partially supported claims should be narrowed to the supported statement or assigned a more appropriate evidence classification.

The validation process should not be treated as infallible. Its performance must be measured against independently reviewed examples.

#### 5.3 Absence Claims

Claims about the absence of a function, dependency, or behaviour require explicit search information.

For such findings, Code0 should record:

- Search scope.
- Search method.
- Repository revision.
- Known exclusions or limitations.

Example:

**Finding:** No additional direct calls to `LocalData.save()` were found.

**Search scope:** TypeScript and TSX files in the current repository.

**Evidence classification:** Interpretation.

**Limitation:** This search does not establish the absence of dynamic calls or references outside the searched scope.

#### 5.4 Operational Requirements

| ID | Requirement |
|---|---|
| NFR-08 | Evidence validation must not block access to the primary generated response. |
| NFR-09 | The system should measure additional processing time introduced by validation. |
| NFR-10 | Validation failures must produce an explicit unavailable state rather than an unsupported evidence label. |
| NFR-11 | Source references must be associated with the correct repository revision wherever revision metadata is available. |

#### 5.5 Additional Acceptance Criteria

6. Source references can be checked against the original repository revision when that information is available.
7. Changed source files are identified without silently replacing the original evidence.
8. The support-validation process distinguishes supported, partially supported, unsupported, and indeterminate claims.
9. Absence claims include their search scope and known limitations.
10. Failure of the evidence-validation process does not prevent the primary answer from being displayed.
11. Validation latency and failure rates are measured during testing.

#### 5.6 Additional Risks

| Risk | Mitigation |
|---|---|
| Source changes after analysis | Preserve original revision and source metadata |
| Independent validator makes incorrect judgements | Evaluate against independently reviewed test data |
| Search results are mistaken for proof of absence | Record search scope and exclusions |
| Validation increases latency or cost | Test the accuracy-cost trade-off before implementation |
| Validation service fails | Display an unavailable state and preserve the original response |

### Revised Discovery Decision

Proceed only after establishing that Code0 can obtain reliable source references and sufficient file-access information.

The accuracy trial should evaluate the reference checker and support validator separately.

If claim-level support validation does not meet the proposed accuracy threshold, release checked source navigation without evidence labels.

The feature should improve developer judgement, not replace it.