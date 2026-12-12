# Wallflower and stock in the Xci archive

The wallflower Harvest figure places WHRI 8525 and WHRI 8473 together near CFBP 1606R. WHRI 8960 appears separately in the group labelled pv. *campestris*. This is a reading of an earlier figure with a different sample set. Its topology and branch support cannot be transferred to the PhaME trees.

| Harvest label | Metadata accession | BioSample |
| --- | --- | --- |
| WHRI 8525 | GCF_003410215.1 | SAMN09828783 |
| WHRI 8473 | GCF_003410175.1 | SAMN09828782 |
| WHRI 8960 | GCF_035011845.1 | SAMN36293677 |

Historical notes use “Xce” for wallflower-associated groups in both Xci-like and Xcc-like contexts. Treat this as a working label. Keep the host of isolation, tree placement and pathovar determination separate. WHRI 10069A and 10069B have distinct BioSamples (SAMN39908771 and SAMN39908772). Keep both suffixes. WHRI 10004 is associated with shepherd’s purse in the German collection draft. Its pathovar field is blank in this archive.

### Literature

- [Stock seed and its associated microbiome](https://pubmed.ncbi.nlm.nih.gov/42535886/) provides context for *Matthiola incana*.
- [Tancos et al. (2024)](https://doi.org/10.1094/PDIS-11-23-2391-SR) discuss garlic mustard isolates. Treat these as an external comparison until an accession establishes overlap with this archive.

## Historical labels shared by both archives

The [historical index](historical_labels.tsv) transcribes seven Xci and four Xcr entries from a working accession list. All eleven have candidates in both repositories with matching strain text, accession digits and version. The original list uses GenBank and the metadata use RefSeq. Confirm the pairing from an assembly report before merging records. These selected entries do not define the full study population.

## Tree identifier audit

Of 188 tips, 80 match metadata accessions exactly and 107 have a candidate differing only in archive prefix. The remaining tip is labelled WHRI_5212_Xcc_Race_3. GCF_020783795.1 (NCPPB 1067) is the only metadata row left unmatched. There is no basis for pairing it with the named tip.

GCA_035023825.1 also appears as an accession tip and maps to WHRI 5212 (NCPPB 528). The separate named tip may represent the reference. Retain both tips until input provenance resolves the apparent duplication.

The [tip ledger](tree_labels.tsv) compares the later tree directly with metadata. The [earlier audit](../ARCHIVE_AUDIT.md) compares an accession list with metadata. These are separate comparisons. NA indicates a missing identifier or field. A prefix candidate is a lead for review, not a verified assembly pair.

Run from the repository root with Python 3 to check the archived ledger. The parser expects the unquoted labels and branch lengths in this tree.

```bash
python3 scripts/audit_tree_labels.py | diff -u docs/tree_labels.tsv -
```
