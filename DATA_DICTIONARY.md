# Data Dictionary — KadaknathGR Release 1.0

This document describes the 12 primary files distributed in the **KadaknathGR Release 1.0** Zenodo archive and served via [KadaknathGRdb](https://kgrdb.icar-dpr.cdfd.org.in).

---

## Release 1.0 Archive Manifest

| File Name | Format | Contents | Record Count / Dimensions |
| :--- | :--- | :--- | :--- |
| `KadaknathGR_transcripts.gtf` | GTF | Integrated transcript annotation on *Gallus gallus* GRCg7b with GFFcompare class codes | 105,840 transcripts (46,949 loci) |
| `KadaknathGR_transcripts.fa` | FASTA | Nucleotide sequences of all integrated transcript models | 105,840 sequences |
| `KadaknathGR_representative.fa` | FASTA | Longest representative transcript sequence per genomic locus | 46,420 sequences |
| `KadaknathGR_peptides.fa` | FASTA | Translated peptide sequences of TransDecoder predicted ORFs (>= 100 aa) | 119,220 peptides |
| `KadaknathGR_TPM.tsv` | TSV | Transcript-by-library abundance matrix in Transcripts Per Million (Salmon v1.10) | 105,546 x 15 |
| `KadaknathGR_counts.tsv` | TSV | Transcript-by-library estimated read counts (Salmon v1.10) | 105,546 x 15 |
| `KadaknathGR_samples.tsv` | TSV | Sample metadata: SRA run, bird ID, recorded tissue, expression-supported tissue, recorded sex, W transcripts, read pairs | 15 libraries |
| `KadaknathGR_annotation.tsv` | TSV | Combined functional annotation table (eggNOG-mapper, Swiss-Prot, *G. gallus* proteome, NCBI NR, InterProScan) | One row per assignment |
| `KadaknathGR_lncRNA.tsv` | TSV | Computational lncRNA candidates with evidence tier (Tiers 1-3), GFFcompare class code, and classifier calls (CPAT, CPC2, PLEK) | 13,054 candidates |
| `KadaknathGR_isoforms.tsv` | TSV | Candidate splice isoforms (GFFcompare class code `j`) absent from Ensembl release 113 | 5,592 isoforms (3,943 genes) |
| `KadaknathGR_SSR.tsv` | TSV | Transcriptomic SSR loci with repeat class, motif, transcript coordinates, and *in silico* Primer3 pairs | 122,201 SSRs (109,271 with primers) |
| `KadaknathGR_BUSCO.zip` | ZIP | Complete BUSCO v6.1.0 (`aves_odb12`) full tables for all 5 assembly stages | 5 BUSCO runs |

---

## Identifier Linkage and Gene-Level Aggregation

- **Transcript Identifiers:** Transcript IDs are consistent across `KadaknathGR_transcripts.gtf`, `KadaknathGR_transcripts.fa`, `KadaknathGR_TPM.tsv`, `KadaknathGR_counts.tsv`, `KadaknathGR_lncRNA.tsv`, `KadaknathGR_isoforms.tsv`, and `KadaknathGR_SSR.tsv`.
- **Gene-Level Expression Queries:** To summarize gene-level abundance (e.g., for pigmentation genes such as *EDN3*, *EDNRB2*, *SOX10*, *MITF*, *KIT*, *PMEL*, *MLANA*, *TYRP1*, *DCT*, and *TYR*), match all corresponding `transcript_id` entries via `cmp_ref_gene` or `cmp_ref` in `KadaknathGR_transcripts.gtf` and sum transcript TPM values per gene.
- **Experimental Caveat for Primers and Candidates:** *In silico* SSR primer pairs (109,271 loci), computational lncRNA tiers (13,054 entries), and candidate splice isoforms (5,592 entries) represent computational predictions and require experimental validation prior to downstream biological claims.
