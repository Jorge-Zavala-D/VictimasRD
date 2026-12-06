# Appendix F integration and private packet refresh — 7 December 2026

**Internal manuscript update only. Submission and public release remain on hold.**
This records implementation of the [approved Appendix F proposal](proposals/2026-12-06-world-development-appendix-f-57-inputs.md).
The [6 December clearance review](WORLD_DEVELOPMENT_CLEARANCE_2026-12-06.md)
remains the record of journal requirements and unresolved permissions.

## Applied scope

Only `World Development Manuscript/appendix/F_replication_transparency.tex`
in the configured Dropbox-synced Overleaf tree was changed. The two exact
approved substitutions preserve 55 as a historical count and document 57
active inputs: six main and 51 appendix exhibits (33 tables and 24 figures).
The other 198 files in the prior 199-file tree are byte-identical. No other
manuscript, bibliography, ethics or disclosure text was changed. No research
data, Stata code, estimates, generated inputs or release fields were modified.

| Identity | SHA-256 |
|---|---|
| Appendix F before | `49d22bd24e7859542857d479f141091ab28d885696de3556a66472a5b6ab344d` |
| Appendix F approved and applied | `9f553c04f0aa82f3938d1d30a69f3407ce41c2da65191ea991e88a721799d51c` |
| Unchanged canonical input ledger | `b3a4873acf011130b7d0ead6e9e9fd6aedb53a9768874c8c375bb349f65fb6bb` |

The [57-input ledger](../metadata/overleaf-identification-integration-2026-11-02/generated-inputs.csv)
was checked against canonical Git bytes, the synced destinations before and
after the edit, and the members of the refreshed editable archives. Each
destination appears in its expected compiled document. All 57 entries remain
approved for the internal draft only; their submission and release flags are zero.

## Build and artifact verification

- TeX Live rebuilt both entry points using isolated copies of the synced TeX
  source and the shared live bibliography. The two private editable archives
  separately restored and rebuilt from clean directories, with their reviewed
  package-local bibliography unchanged. Rendered outputs agree across the
  synced-source and restored-archive builds. The compiled bibliography bytes
  are unchanged and all 41 distinct citation keys resolve across the pair.
- The main paper is still 42 pages, with identical extracted text and rendered
  pages. The appendix is still 100 pages. Only pages 94–95 differ in text and
  rendering; the revised pages match the approved preview and were inspected
  at readable scale. Both new links work: Table A20 on page 70 and Table A21
  on page 71. Table numbers, destinations and the generated tables are unchanged.
- Final logs contain no compile errors, unresolved citations/references,
  duplicate destinations/labels or overfull boxes. The pre-existing appendix
  underfull-box count is unchanged. Targeted anonymity checks covered the
  blinded source, PDF text, metadata, attachments and link actions. The generic
  offline journal helper lacks a World Development profile; its known parser
  flags do not supersede the direct label, bibliography and anonymity checks.

## Private handoff and remaining clearance

The new local, ignored packet is `build/wdc1207/START-HERE.md` (packet
`WD-CLEARANCE-2026-12-07`). Its 36-file candidate inventory has SHA-256
`ced7a40bc18cf5944c3a9ca153dfd33c7f28eb42ecf43d7a155ba1ea6497bbd1`.
Only the blinded appendix PDF and editable appendix ZIP changed. Their combined
source inventory with the main ZIP is still 82 members; Appendix F is the only
changed archive member. The 34 other candidates, including the main PDF and
ZIP, editor-only drafts and held artwork, are byte-identical to the prior
packet. The earlier packet remains intact. Private proofs, source backups,
source closures and receipts stay out of version control.

The Appendix F item is closed on the unsigned sign-off sheet. Formal ethics
reconciliation, custodian permissions for third-party review or release, author
confirmations, declaration and artwork requirements, and any authenticated
editorial checks remain open. Local source compilation and archive restoration
are neither a cloud Overleaf build nor empirical replication on another
machine. No repository staging, commit, push, upload, submission or release
was performed.
