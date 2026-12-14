# Bioinformatic Workflow and Software Specifications

This document summarizes the computational stages, software versions, and key parameters used to construct **KadaknathGR Release 1.0** from the 15 paired-end RNA-Seq libraries (`PRJNA970558`).

---

## 1. Biological Material and Sequencing

- **Animals:** Two healthy, randomly bred 20-week-old female Kadaknath chickens maintained at ICAR-Directorate of Poultry Research, Hyderabad (ethics approval: `IAEC/DPR/20/3`; reporting aligned with ARRIVE 2.0 guidelines).
- **Tissue Allocation (`n = 1` per tissue):**
  - **Bird 1 (12 tissues):** Bone marrow, breast muscle, crop, hypothalamus, kidney, large intestine, leg muscle, liver, ovary, pituitary gland, small intestine, spleen.
  - **Bird 2 (3 tissues):** Bursa of Fabricius, pancreas, thymus.
- **RNA Extraction & QC:** Qiagen miRNeasy Kit with on-column DNase treatment; Agilent 4200 TapeStation (RNA Integrity Number equivalent >= 8.0); Qubit 4 fluorometer.
- **Library Preparation & Sequencing:** NEBNext Ultra II Directional RNA Library Prep Kit (500 ng input, strand-specific dUTP, poly(A) selection, 12 PCR cycles); sequenced on Illumina HiSeq X (150-bp paired-end), yielding **513,250,220 raw** and **362,055,594 clean** read pairs.

---

## 2. Software Stack and Parameters

| Stage | Software / Resource | Version | Key Parameters / Notes |
| :--- | :--- | :--- | :--- |
| Read Quality Control | FastQC | v0.12.1 | Per-library read quality assessment; adapter/quality trimming |
| Reference Genome & Annotation | *Gallus gallus* GRCg7b | Ensembl release 113 | Common genomic coordinate framework |
| Splice-Aware Alignment | HISAT2 | v2.2.1 | Default paired-end settings; per-library alignment to GRCg7b |
| Alignment Processing | SAMtools | v1.19 | Coordinate sorting and BAM indexing |
| Reference-Guided Reconstruction | StringTie | v2.2.1 | Per-library reconstruction guided by Ensembl 113, followed by `stringtie --merge` (126,659 merged models) |
| Complementary *De Novo* Assembly | Trinity | v2.15.2 | Pooled clean reads (`--max_memory 100G --CPU 16`); 697,596 raw contigs |
| Redundancy Reduction | CD-HIT-EST | v4.8.1 | 95% sequence identity clustering (418,557 sequences) |
| Transcript Integration | GFFcompare & gffread | v0.12.10 | Comparison against Ensembl 113; 105,840 integrated models (46,949 loci); 46,420 longest-per-locus representative sequences |
| Completeness Assessment | BUSCO | v6.1.0 | Transcriptome mode against `aves_odb12` (6,251 avian orthologues) |
| Transcript Quantification | Salmon | v1.10 | Quasi-mapping mode against integrated transcript FASTA; 15-library TPM and estimated counts matrices |
| ORF Prediction | TransDecoder | v5.7.1 | Minimum ORF length >= 100 amino acids (119,220 predicted ORFs) |
| Sequence Homology | DIAMOND | v2.1.8 | `blastp --more-sensitive`, E-value <= 1e-5 against UniProt/Swiss-Prot (2023_04), *G. gallus* proteome, and NCBI NR (representative ORFs) |
| Orthology & Pathways | eggNOG-mapper | v2.1.9 | Orthology, Gene Ontology, and pathway assignments |
| Protein Domains | InterProScan | v5.67-99.0 | Conserved domains, protein families, and functional motifs |
| lncRNA Classification | CPAT, CPC2, PLEK | v3.0.4, v1.0.1, v1.2 | Retained candidates called non-coding by >= 2 of 3 tools; tiered against Ensembl 113 via GFFcompare (13,054 candidates) |
| Splice Isoform Detection | GFFcompare | v0.12.10 | Class code `j` (shared splice junction, novel transcript structure): 5,592 models across 3,943 genes |
| SSR Mining & Primer Design | MISA & Primer3 | v2.1, v2.5 | Mono- to hexanucleotide repeats (min repeats: 10, 6, 5, 5, 5, 5); primers: 100-300 bp product, Tm 57-63 C, GC 40-60% |
| Exploratory Visualization | Python (pandas, NumPy, scikit-learn, matplotlib, seaborn) | Python v3.9 | `log2(TPM + 1)` transformation, PCA, and hierarchical clustering |
