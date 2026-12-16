### Additional Requirements and Clarifications

#### 5.1 Context Recording Rules

The context record must distinguish between:

- Files retrieved by the analysis system.
- File content actually supplied to the model.
- Context reused from an earlier conversation turn.
- User-provided files or attachments.
- Context sources that cannot be independently verified.

Only confirmed model-input content should be counted as content read for an answer.

If the underlying provider does not expose sufficient telemetry, Code0 must disclose that limitation rather than claim complete coverage.

#### 5.2 Repeated and Partial Reads

When the same file is consulted multiple times:

- Consolidate overlapping line ranges in the user interface.
- Preserve the original read events in the underlying record.
- Display separate ranges when only portions of a file were supplied.
- Display "Full file" only when the complete file content was supplied.

#### 5.3 Follow-up Investigations

Each generated answer must have its own context record.

If a follow-up uses context from an earlier answer, identify it as reused context rather than presenting it as a new file read.

This allows developers to distinguish newly inspected material from previously available information.

#### 5.4 Source Freshness

The context record should retain the source file identity and, where feasible, a content version or hash from the time of analysis.

If the file subsequently changes or disappears, display an appropriate notice:

- Source unchanged.
- Source modified since analysis.
- Source unavailable.

Opening a modified file should not imply that its current contents are identical to those used to generate the original answer.

#### 5.5 Additional Acceptance Criteria

8. Repeated reads of the same file are consolidated without losing the recorded line ranges.
9. Follow-up answers distinguish newly supplied context from reused context.
10. Provider-side file access that cannot be observed is explicitly identified as unavailable.
11. Modified or deleted files are distinguishable from the original source context.
12. The interface never presents a partial or unverified context record as exhaustive.

#### 5.6 Additional Risk

| Risk | Mitigation |
|---|---|
| Provider telemetry does not expose complete model-input context | Display a coverage limitation and avoid claiming completeness |
| Repeated reads create duplicate entries | Consolidate displayed ranges while retaining underlying events |
| Source files change after an answer is generated | Preserve source version metadata where feasible |
| Follow-up answers reuse earlier context | Maintain separate context records for each answer |

### Revised Discovery Exit Condition

Before implementation, confirm whether Code0 can reliably obtain:

1. Repository indexing status.
2. File-access events.
3. Actual model-input source information.
4. Line ranges or equivalent source-location metadata.
5. Context reuse information across follow-up turns.

If only some information is available, reduce the MVP scope accordingly. Do not promise a level of transparency that the underlying systems cannot support.