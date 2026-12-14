# KadaknathGR: A Multi-Tissue Transcriptomic Resource for the Indigenous Kadaknath Chicken

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25189070.svg)](https://doi.org/10.5281/zenodo.25189070)
[![Data License: CC BY 4.0](https://img.shields.io/badge/Data_License-CC_BY_4.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)
[![NCBI BioProject](https://img.shields.io/badge/NCBI_BioProject-PRJNA970558-007ec6.svg)](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA970558)
[![NCBI SRA](https://img.shields.io/badge/NCBI_SRA-SRR24519259--SRR24519273-059669.svg)](https://www.ncbi.nlm.nih.gov/sra?term=PRJNA970558)
[![Reference Genome](https://img.shields.io/badge/Reference-GRCg7b_Ensembl_113-475569.svg)](https://www.ensembl.org/Gallus_gallus/Info/Index)
[![Database Portal](https://img.shields.io/badge/Database_Portal-KadaknathGRdb-0284c7.svg)](https://kgrdb.icar-dpr.cdfd.org.in)
[![Release](https://img.shields.io/badge/Release-v1.0.0-1e40af.svg)](https://github.com/lgi-cdfd/kgrdb/releases/tag/v1.0.0)

**Zenodo DOI (v1.0.0):** `10.5281/zenodo.25189070` ([https://doi.org/10.5281/zenodo.25189070](https://doi.org/10.5281/zenodo.25189070)) | **Concept DOI (All Versions):** `10.5281/zenodo.25189069` ([https://doi.org/10.5281/zenodo.25189069](https://doi.org/10.5281/zenodo.25189069))

---

## Authors & Affiliations

**S. P. Yadav**<sup>1\*</sup>, **A. K. Mahato**<sup>2\*</sup>, **E. Ramesh**<sup>2\*</sup>, **S. S. Paul**<sup>1</sup>, **S. Jayakumar**<sup>1</sup>, **R. N. Chatterjee**<sup>1</sup>, **M. R. Reddy**<sup>1</sup>, **P. Kushwaha**<sup>2</sup>, **L. L. Prince**<sup>1</sup>, **U. Rajkumar**<sup>1</sup>

1. **ICAR-Directorate of Poultry Research (ICAR-DPR)**, Rajendranagar, Hyderabad, India
2. **BRIC-Centre for DNA Fingerprinting and Diagnostics (BRIC-CDFD)**, Uppal, Hyderabad, India

<sup>\*</sup>These authors contributed equally. Correspondence: `yadav.satyapal@gmail.com` or `ajaybioinfo@gmail.com`

---

## 1. Overview

**KadaknathGR** is a multi-tissue transcriptomic resource for the indigenous Indian black-flesh chicken breed **Kadaknath** (*Gallus gallus domesticus*; NBAGR Accession: `INDAI_CHICKEN_1000_KADAKNATH_12009`; Geographical Indication Application No. 378). The resource was generated from strand-specific, poly(A)-selected paired-end RNA sequencing of **15 anatomical tissues** collected from two healthy 20-week-old female birds (12 tissues from Bird 1 and 3 tissues from Bird 2; one library per tissue).

Reference-guided transcript reconstruction against the *Gallus gallus* GRCg7b genome (Ensembl release 113) was complemented by pooled *de novo* transcript assembly, producing an integrated annotation of **105,840 transcript models** across **46,949 genomic loci** and **46,420 representative sequences** (longest transcript per locus). The resource integrates transcript sequences, per-tissue abundance matrices (TPM and estimated read counts), functional annotations, candidate splice isoforms, tiered long non-coding RNA (lncRNA) candidates, and transcript-derived simple sequence repeats (SSRs) with *in silico* primer designs.

> **Scope & Design Note:** Each of the 15 tissues is represented by a single sequencing library (`n = 1`), and bird identity is partly confounded with tissue identity (bursa of Fabricius, pancreas, and thymus originate from Bird 2; the remaining 12 tissues originate from Bird 1). Expression profiles are provided for descriptive exploration, transcript discovery, and hypothesis generation rather than population-level differential expression testing.

---

## 2. Release 1.0 Quantitative Summary

All numerical values below have been cross-checked against the primary manuscript tables and summary outputs.

| Resource Component | Count / Metric | Summary Detail |
| :--- | ---: | :--- |
| Sequencing libraries | 15 | 12 tissues (Bird 1), 3 tissues (Bird 2); 150-bp paired-end |
| Raw paired-end read pairs | 513,250,220 | Illumina HiSeq X across 15 libraries |
| Clean paired-end read pairs | 362,055,594 | Range: 16,088,024 to 51,224,298 per library |
| Mean HISAT2 overall alignment | 92.58% | Range: 88.84% (leg muscle) to 97.65% (pancreas) |
| Mean concordant unique alignment | 84.11% | Range: 77.50% (spleen) to 89.12% (thymus) |
| Integrated transcript models | 105,840 | 46,949 loci; 18,665 multi-transcript loci; N50 = 4,904 bp |
| Representative sequences | 46,420 | Longest transcript per locus; N50 = 4,120 bp |
| Predicted ORFs (TransDecoder) | 119,220 | Minimum length >= 100 amino acids |
| ORFs annotated (at least one source) | 117,855 | 98.86% of predicted ORFs |
| Representative sequences annotated | 45,892 | 98.86% of 46,420 representative sequences |
| Candidate splice isoforms (class code `j`) | 5,592 | Associated with 3,943 genes (absent from Ensembl 113) |
| Computational lncRNA candidates | 13,054 | Tier 1: 6,415 (49.1%); Tier 2: 2,088 (16.0%); Tier 3: 4,551 (34.9%) |
| Transcriptomic SSR loci | 122,201 | Detected across 49,646 transcripts (mono- to hexanucleotide) |
| SSR loci with designed primer pairs | 109,271 | 89.4% of predicted SSRs (*in silico* Primer3 designs) |

---

## 3. Assembly Progression and Completeness (BUSCO v6.1.0, `aves_odb12`)

BUSCO completeness was evaluated in transcriptome mode against `aves_odb12` (6,251 avian orthologues). Exact values are also archived in [`metadata/assembly_metrics.tsv`](metadata/assembly_metrics.tsv).

| Stage | Sequences | Total Length (bp) | Mean Length (bp) | N50 (bp) | GC (%) | BUSCO Complete (%) | Single-Copy (%) | Duplicated (%) | Fragmented (%) | Missing (%) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| StringTie merged | 126,659 | 410,841,104 | 3,243.7 | 4,714 | 46.78 | 99.3 | 11.0 | 88.3 | 0.3 | 0.4 |
| Raw Trinity | 697,596 | 725,377,511 | 1,039.8 | 2,444 | 45.82 | 96.1 | 11.0 | 85.1 | 1.3 | 2.6 |
| CD-HIT-EST (95%) | 418,557 | 380,886,870 | 910.0 | 2,050 | 45.80 | 95.7 | 24.1 | 71.6 | 1.9 | 2.4 |
| Integrated models | 105,840 | 344,875,183 | 3,258.5 | 4,904 | 46.31 | 99.2 | 13.2 | 86.0 | 0.3 | 0.5 |
| Representative set | 46,420 | 132,297,000 | 2,850.0 | 4,120 | 46.12 | 94.6 | 83.0 | 11.6 | 2.2 | 3.2 |

Reference concordance against Ensembl GRCg7b release 113 matched **72,162 of 72,622** reference transcripts (**99.4%** transcript-level sensitivity; **100.0%** base-level and **99.9%** intron-level sensitivity) while identifying **19,333** loci and **77,338** exons not classified as reference matches.

---

## 4. Functional Annotation, lncRNA Tiers, and SSR Distribution

### 4.1 Functional Annotation Coverage

| Annotation Source | Input Unit | Annotated (n) | Annotated (%) |
| :--- | :--- | ---: | ---: |
| eggNOG-mapper v2.1.9 | 119,220 ORFs | 69,341 | 58.2 |
| DIAMOND v2.1.8 vs. UniProt/Swiss-Prot (2023_04) | 119,220 ORFs | 54,230 | 45.5 |
| DIAMOND v2.1.8 vs. *Gallus gallus* proteome | 119,220 ORFs | 92,105 | 77.3 |
| DIAMOND v2.1.8 vs. NCBI NR | 46,420 representative sequences | 45,180 | 97.3 |
| InterProScan v5.67-99.0 | 119,220 ORFs | 78,540 | 65.9 |
| At least one source (representative level) | 46,420 representative sequences | 45,892 | 98.86 |
| At least one source (ORF level) | 119,220 ORFs | 117,855 | 98.86 |

### 4.2 Computational lncRNA Candidate Tiers (13,054 Total)

Candidates classified as non-coding by at least two of three tools (CPAT v3.0.4, CPC2 v1.0.1, PLEK v1.2) were categorized against Ensembl GRCg7b release 113:

| Tier | Classification | Count | Share (%) |
| :--- | :--- | ---: | ---: |
| Tier 1 | Known reference match (`=`) | 6,415 | 49.1 |
| Tier 2 | Novel intronic (`i`) | 714 | 5.5 |
| Tier 2 | Novel antisense (`x`) | 692 | 5.3 |
| Tier 2 | Novel intergenic (`u`) | 662 | 5.1 |
| Tier 2 | Novel sense-overlapping (`o`) | 20 | 0.2 |
| Tier 3 | Putative; no direct reference support | 4,551 | 34.9 |
| **Total** | **All computational lncRNA candidates** | **13,054** | **100.0** |

### 4.3 Transcriptomic SSR Catalogue (122,201 Total in 49,646 Transcripts)

| Repeat Class | SSR Count | Share (%) |
| :--- | ---: | ---: |
| Mononucleotide | 92,164 | 75.4 |
| Dinucleotide | 11,903 | 9.7 |
| Trinucleotide | 12,657 | 10.4 |
| Tetranucleotide | 2,951 | 2.4 |
| Pentanucleotide | 1,744 | 1.4 |
| Hexanucleotide | 782 | 0.6 |
| **Total SSRs** | **122,201** | **100.0** |

*In silico* flanking primer pairs (100-300 bp product size, 57-63 C Tm, 40-60% GC) were designed for **109,271 loci (89.4%)**.

---

## 5. Repository Structure

This repository maintains versioned methodological documentation, data schemas, and machine-readable summary tables for KadaknathGR Release 1.0 (large processed sequence/matrix files are archived on Zenodo and served via KadaknathGRdb):

```text
kgrdb/
├── README.md                                  # Resource overview and Release 1.0 summary
├── WORKFLOW.md                                # Bioinformatic pipeline stages, tool versions, and parameters
├── DATA_DICTIONARY.md                         # File-level schema for the Zenodo Release 1.0 record
├── CITATION.cff                               # Machine-readable citation metadata
├── .zenodo.json                               # Zenodo archive metadata for GitHub release sync
├── LICENSE                                    # CC-BY-4.0 license text
└── metadata/
    ├── samples.tsv                            # 15-library sequencing and alignment summary (Table 1)
    ├── assembly_metrics.tsv                   # Stage-wise assembly and BUSCO metrics (Table 2)
    ├── functional_annotation_summary.tsv      # Functional annotation coverage (Table 3)
    ├── lncrna_tiers.tsv                       # lncRNA computational evidence tiers (Table 4)
    └── ssr_summary.tsv                        # SSR repeat-class distribution and primer summary
```

---

## 6. Data Availability and Web Portal

- **Raw RNA-Seq Reads:** Deposited at NCBI Sequence Read Archive under BioProject **[PRJNA970558](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA970558)** (run accessions `SRR24519259` through `SRR24519273`).
- **Interactive Web Portal:** **[KadaknathGRdb](https://kgrdb.icar-dpr.cdfd.org.in)** provides registration-free access to transcript/annotation search, SSR mining, 15-tissue Expression Atlas, JBrowse 2 linear genome browser (GRCg7b), local NCBI BLAST+, Primer3 assay design, *in silico* PCR, sequence extraction, and bulk downloads.
- **Archival Release Files:** All 12 Release 1.0 files (GTF, FASTA, TPM/count matrices, functional annotations, lncRNA, splice isoforms, SSR catalog, and BUSCO full tables) are documented in [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md) and archived via Zenodo.

---

## 7. Funding and Institutional Acknowledgements

This work was supported by the **Indian Council of Agricultural Research (ICAR)**, Department of Agricultural Research and Education (DARE), Government of India, under project **ANSCDPRSIL202000100071**. Institutional support was provided by:

- **ICAR-Directorate of Poultry Research (ICAR-DPR)**, Rajendranagar, Hyderabad, India (germplasm maintenance, animal ethics approval `IAEC/DPR/20/3`, biological sampling).
- **BRIC-Centre for DNA Fingerprinting and Diagnostics (BRIC-CDFD)**, Uppal, Hyderabad, India (computational infrastructure, bioinformatics, and KadaknathGRdb web server hosting).

---

## 8. Citation and Correspondence

If you use KadaknathGR data or tools, please cite the dataset and associated manuscript (see [`CITATION.cff`](CITATION.cff)):

> Yadav, S. P.\*, Mahato, A. K.\*, Ramesh, E.\*, Paul, S. S., Jayakumar, S., Chatterjee, R. N., Reddy, M. R., Kushwaha, P., Prince, L. L., & Rajkumar, U. **KadaknathGR: A Multi-Tissue Transcriptomic Resource for the Indigenous Kadaknath Chicken.** (*In preparation / Release 1.0*).

**Correspondence:**
- Dr. Satya Pal Yadav (ICAR-DPR): `yadav.satyapal@gmail.com` / `satyapal.yadav774@icar.org.in`
- Dr. Ajay Kumar Mahato (BRIC-CDFD): `ajaybioinfo@gmail.com` / `akmahato@cdfd.org.in`
