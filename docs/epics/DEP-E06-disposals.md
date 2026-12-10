---
id: DEP-E06
title: Disposals
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-014, DEP-BR-016, DEP-BR-017, DEP-BR-035, DEP-BR-056, DEP-BR-057, DEP-BR-060, DEP-BR-061, DEP-BR-064, DEP-BR-083, DEP-BR-089, DEP-BR-090, DEP-BR-091, DEP-BR-092, DEP-BR-093, DEP-BR-094, DEP-BR-095, DEP-BR-096, DEP-BR-104, DEP-BR-111, DEP-BR-112, DEP-BR-114, DEP-BR-118, DEP-EX-12, DEP-EX-13, DEP-13, DEP-15, DEP-16.6, DEP-19.1]
needs: [DEP-E02, DEP-E03, DEP-E04, DEP-E05]
---

# DEP-E06 Disposals

## Goal

At the end of this epic a full or partial disposal notified by the Asset Register is
depreciated in its period and derecognised in the run of that period: the final depreciation
and the derecognised accumulated depreciation are posted to the disposal clearing account, a
fully disposed profile is closed when the run is posted, and the retained part of a partial
disposal is depreciated on by a new segment. Late disposal notices are derecognised and
reversed in the next run, transfers between legal entities close one profile and open another,
and several events in one period apply in a fixed order. General Accounting finds in the
clearing account what it needs to record the result of the disposal.

## Scope

- Disposals taken only from the notices of the Asset Register, the period of disposal
  depreciated in full, full disposal closing the profile at posting, partial disposal by the
  share of the disposed cost, recalculation of the retained part (DEP-15.1: DEP-BR-089,
  DEP-BR-090, DEP-BR-091, DEP-BR-092, DEP-BR-093; DEP-BR-014, DEP-BR-016, DEP-BR-017).
- Disposal postings, summarised and labelled `DISP` (DEP-BR-094, DEP-BR-060, DEP-BR-061,
  DEP-BR-064); late disposal notices with derecognition and reversal in the next run
  (DEP-BR-095); disposal of profiles not depreciated in the period, including `NOT_DEPRECIATED`
  ones closed without depreciation postings (DEP-BR-096, DEP-BR-035).
- Transfers between legal entities as a full disposal and a new capitalisation (DEP-BR-083).
- Several events for one asset in one period, applied in the order of DEP-16.6 (DEP-BR-104).
- Disposal notices received during a run and their effect on it (DEP-BR-056, DEP-BR-057);
  each notice processed once (DEP-BR-114).
- The event `DisposalDepreciationCompleted` and the state change to `CLOSED` (DEP-BR-111,
  DEP-BR-112); the audit trail (DEP-BR-118); roles and access (DEP-BR-001, DEP-BR-002,
  DEP-BR-004).

## Acceptance examples

DEP-EX-12 (full disposal) and DEP-EX-13 (partial disposal).

## Out of this epic

- Proceeds, gains and losses on disposal, recorded by General Accounting (out of scope by
  DEP-1.3).
- Derecognition in the balances by category and cost centre: DEP-E07.
