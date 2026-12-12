# Comparative genomic context of *Xanthomonas campestris* pv. *incanae*

Historical comparative genome records centred on XCI, with a broad *X. campestris* context. The historical directory label is not an independently verified pathovar assignment.

Wallflower isolates appear in two parts of the historical Harvest tree. The [wallflower comparison and tree audit](docs/collection_context.md) traces those labels to the archive and explains why 188 tips cannot be counted as 188 independent isolates.

## Project scope

| Resource | Count |
| --- | ---: |
| Accession-list entries | 192 |
| Unique exact accession identifiers | 187 |
| Unique metadata assembly identifiers | 188 |
| Exact identifier overlap | 80 |
| Earlier tree terminal labels (text audit) | 178 |
| Accession-labelled tree terminal labels (text audit) | 188 |

![Historical accession accounting](docs/figures/accession-accounting.svg)

The inventories represent distinct historical records. Exact accession matching does not reconcile GenBank and RefSeq counterparts or assembly revisions. See [archive audit](ARCHIVE_AUDIT.md).

## Scientific methods

The retained environment inventory lists PhaME 1.0.3 ([Shakya et al., 2020](https://doi.org/10.1038/s41598-020-58356-1)) and FastTree 2.1.11 ([Price et al., 2010](https://doi.org/10.1371/journal.pone.0009490)). PhaME provides comparative evolutionary context; FastTree estimates phylogenetic relationships. These versions describe the archived environment, not independently confirmed executable versions for every result. The two tree outputs are distinct historical analyses and should not be assumed to have equivalent membership.

## Directory guide

| Directory | Research records |
| --- | --- |
| [01_genomes](01_genomes/) | Historical assembly and label inventories |
| [02_ref](02_ref/) | Historical reference provenance |
| [03_workdir](03_workdir/) | Earlier tree and logs |
| [04_phame](04_phame/) | PhaME configuration and environment records |
| [05_workdir](05_workdir/) | Accession-labelled tree and logs |
| [06_dipper2](06_dipper2/) | Historical diagnostic research archive; not validated here |
| [99_genomes_metadata](99_genomes_metadata/) | Assembly metadata |

## Research continuation

- [Archive audit](ARCHIVE_AUDIT.md)
- [Research roadmap](RESEARCH_ROADMAP.md)
- [Research handover](RESEARCH_HANDOVER.md)
- [Companion XCR repository](https://github.com/davidjstudholme/xcr)
- [Central bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes)

The primary scientific opportunity is a careful comparative taxonomic and evolutionary synthesis. Historical diagnostic records are preserved but are not evidence of validated assay performance.
