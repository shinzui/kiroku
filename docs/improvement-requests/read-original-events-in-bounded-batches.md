---
type: Improvement Request
title: Read original events in bounded batches
description: >-
  Let callers fetch the first or an exact original event from each of up to 100 named
  streams in one database round trip, with the stream state needed to reject missing,
  linked, deleted or truncated evidence.
generated:
  by: openai/gpt-6.3-astra
  at: "2026-12-29T00:24:54Z"
timestamp: "2026-12-29T00:24:54Z"
requestId: IR-22
status: proposed
origin: mori://shinzui/kotei/okf/friction-log/concepts/FRIC-188
reviews:
  - kind: model
    reviewer: codex
    reviewed_at: "2026-12-29T00:24:54Z"
    document_timestamp: "2026-12-29T00:24:54Z"
    scope: authoring-metadata
    outcome: comments
    provider: openai
    model: gpt-6.3-astra
    context: >-
      Author self-check of the request identity, origin, status and timestamps against
      the bundle profile. No independent review or implementation acceptance.
---

# Read original events in bounded batches

## Why a caller needs this

A deployment page can show the environment recorded when a deployment was created.
It also needs to verify that the original request and policy admission are still
available. If an operator soft-deletes the request stream after projection, the page
can still contain the same row and the subscription can still be caught up.
A projection could provide this guarantee if every relevant lifecycle change also
invalidated its evidence before the next read. The current projection has no such
contract.

Kotei checks the selected originals before returning the page. Forge follows a Run
to its preparation. Deployment follows creation to request to a specific policy
admission, which can occur later in a shared stream. Each step supplies keys for
the next step. Callers need one bulk lookup per step.

## Evidence

In `kiroku-store` 0.13.0.1 and 0.13.0.2, `Kiroku.Store.Read` exposes point
payload reads. `lookupStreamNames` and `lookupEventReferences` batch metadata.
An event UUID alone cannot establish current membership in the requested stream.

The Kotei trial logged these payload SELECT counts for distinct automatic origins.
The point reader met the local HTTP deadlines, but its query count grew with the page.

| Page | Existing direct SQL, 1 or 100 origins | Public prototype, 1 origin | Public prototype, 100 origins |
|---|---:|---:|---:|
| Forge | 2 | 2 | 200 |
| Deployment | 3 | 4 | 400 |

The prototype counts exclude stream metadata, erasure fences, Run authority and
optional reports. Deployment needed both a UUID lookup and a named membership read
for the exact admission. The original measurements and negative cases are in
`mori://shinzui/kotei/plans/214-verify-forge-and-deployment-origins-through-public-store-reads`.
The missing operation blocks the two remaining conversions in
`mori://shinzui/kotei/masterplans/36-remove-direct-kiroku-event-table-reads-from-kotei`.

## Requested behavior

Expose a public Store read for a bounded collection of selectors. Each selector
pairs a stream name with either its original event at local version 1 or an exact
event UUID. Match results by the complete selector. Support several distinct
UUIDs in the same stream and deduplicate identical selectors.

Return the original recorded event through the configured decoder, with its
identity, payload, metadata, original stream ID and local version. Resolve the
named stream, its lifecycle state and membership in the same database snapshot.
A successful match must originate in that stream at that local version. Never
substitute a link, the first surviving event after a gap, or a global position
for a local version.

Let callers distinguish an absent stream from missing or conflicting evidence in
an existing stream and from a store or decode failure. Expose or reject soft
deletion and nonzero truncation even when the requested event remains readable.
A successful batch describes its read snapshot. It makes no promise about later
mutations or consistency across successive batches.

Kiroku owns stream identity, membership and lifecycle checks. Kotei retains
receipt verification, domain ancestry, authorization and application erasure
fences. Existing point reads keep their semantics.

## Acceptance

- Accept at least 100 selectors per call. Document the bound, reject oversized
  inputs before querying and return an empty result without a database call.
- Instrument the PostgreSQL interpreter. One and 100 selectors each use one
  set-based database round trip including lifecycle checks. Check that an
  unrelated increase in event history does not require scanning that history.
- Compare first and exact results with public reads for live originals, including
  a later admission, repeated selectors, two UUIDs in one stream and a UUID
  requested under both its true owner and a linked stream.
- Exercise missing streams, missing events, links at version 1, deleted and
  recreated streams, a truncated prefix, a missing first version and a decode
  failure. Verify that no invalid selector produces a verified original.
- Race a lifecycle change against the batch and verify a consistent snapshot.
  A read begun after the change commits must reflect the new state.
- Demonstrate the public API from a consumer without private SQL. Kotei can then
  repeat its existing page and refusal checks with at most two source batches
  for Forge and three for Deployment, plus its separate application checks.
