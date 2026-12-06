# Appendix F: distinguish the historical 55 inputs from the current 57

**Proposed only; not applied to live Overleaf.** One handwritten file in the
configured Overleaf project: `World Development Manuscript/appendix/F_replication_transparency.tex`.
The original file has SHA-256
`49d22bd24e7859542857d479f141091ab28d885696de3556a66472a5b6ab344d`.
Recheck that identity before any later approved integration.

In “Output provenance, validation and release status,” replace the paragraph
beginning “The project owner approved internal-draft integration” (lines
142–152 of this baseline) with:

```tex
The project owner approved internal-draft integration of 35 reviewed
publication exhibits on 3 October 2026. A subsequent integration added
19 score and covariate diagnostic figures and the unchanged formal
continuity table, bringing the historical count to 55. On 2 November 2026,
two canonical identification and precision tables were added in Appendix~D
(Tables~\ref{tab:exact_sample_audit} and~\ref{tab:primary_identification_precision}).
The active paper and appendix therefore consume 57 checksum-identical
canonical inputs: six main-text exhibits and 51 appendix exhibits, comprising
33 generated tables and 24 figures. The dated integration ledgers record
the exact destinations, checksums and internal-use approvals. These apply
only to the specified copies; they do not authorize journal submission,
public dissemination or use of later generations.
```

Later in the same subsection, replace the sentence spanning lines 184–186,
“The 55 live publication inputs themselves remain byte-identical to their
approved canonical copies,” with:

```tex
All 57 live publication inputs remain byte-identical to the canonical
copies approved for internal-draft use.
```

The [input ledger](../../metadata/overleaf-identification-integration-2026-11-02/generated-inputs.csv)
records the 55 carried-forward copies and two new ones (IDP01–IDP02).
The [integration receipt](../OVERLEAF_IDENTIFICATION_INTEGRATION_2026-11-02.md)
records the earlier approval and placement. No change to a table, figure,
manifest, citation, estimate, or release flag is proposed. This patch does
not resolve the separate ethics, permissions or submission gates.

Acceptance: verify the exact two prose edits and otherwise unchanged source,
recompile the Online Appendix in isolation, check both labels and the
affected pages, and verify all 57 input hashes and usage. Leave the live
file and the uploaded-state flags unchanged until separately authorized.
