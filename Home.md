# *Plasmopara viticola* (Isolate PvH) — De Novo Genome Assembly & Annotation

## 1. Organism & Literature Reference

* **Species:** *Plasmopara viticola* (grapevine downy mildew causal agent; heterothallic diploid oomycete, $2n = 2x = 34$)
* **Isolate:** **PvH** (collected from Eurasian cultivated grapevine *Vitis vinifera* cv. 'Red Globe')
* **Publication Citation:**
  > Zhou, L., Cui, S., Zhang, H., Kong, F., Wang, Q., Wang, Z., Zhou, Y., Li, S., Du, F., Huang, X., & Liu, Y. (2026). Complete genomes of grapevine downy mildew reveal effector cluster evolution driven by complex structural variations. *Horticulture Research*, 13(6), uhag073. https://doi.org/10.1093/hr/uhag073

### Sequencing Data Accessions
* **PacBio Sequel II HiFi Long-Read Run ID:** `SRR30183081` (trimmed via `fastplong` $\rightarrow$ `SRR30183081.trimmed.fastq.gz`)
* **Parent BioProject & Companion Hi-C Metadata:** Linked under NCBI SRA record [`SRR30183081`](https://www.ncbi.nlm.nih.gov/sra/SRR30183081)

---

## 2. Reference vs. De Novo Assembly Comparison (`hifiasm` & `bbmap`)

The primary assembly (`PvH.asm.bp.p_ctg.fa`) was generated from PacBio HiFi reads with `hifiasm --n-hap 2` and evaluated with `bbmap` (`stats.sh`).

| Metric | Published Reference (Zhou et al., 2026 — PvH) | Our Assembly (`PvH.asm.bp.p_ctg.fa`) |
|---|---|---|
| **Ploidy & Karyotype** | Heterothallic diploid ($2n = 2x = 34$; 17 chromosomes) | Diploid (`hifiasm --n-hap 2`, primary contigs) |
| **Total Assembly Size** | **115.3 Mb** | **140.38 Mb** (`140,382,909 bp`; `0.000%` gaps) |
| **Contig / Scaffold Count** | **17** chromosome-level scaffolds (14 telomere-to-telomere) | **612** contigs (`20` contigs $\ge 1\text{ Mb}$ spanning `115.02 Mb`) |
| **Contiguity (N50 / L50 / Max)** | Chromosome-scale (~6.8 Mb mean chromosome length) | **N50: 5.56 Mb** (`L50 = 10` contigs) / **Max: 14.23 Mb** |
| **GC Content** | **44.8%** (chromosome range: `44.1%–46.1%`) | **46.00%** |
| **Protein-Coding Genes** | **14,472** | **33,397** (*ab initio* Helixer, unmasked) |

*Note on assembly size:* Our top 20 contigs ($\ge 1\text{ Mb}$) span **115.02 Mb**, closely matching the published **115.3 Mb** haploid genome size; the additional **~25.36 Mb** across smaller contigs reflects unpurged heterozygous haplotigs and repetitive fragments expected when assembling a diploid genome from HiFi reads without Hi-C scaffolding or haplotig purging.

---

## 3. Completeness Comparison: Nucleotide vs. Protein (`compleasm`)

Assembly nucleotide completeness and Helixer-predicted protein completeness were both evaluated with `compleasm` (`v0.2.10`) against the **`stramenopiles_odb12`** lineage database ($N = 697$ conserved single-copy orthologs).

| `compleasm` Category | Nucleotide Mode (`PvH.asm.bp.p_ctg.fa`) | Protein Mode (`PvH_helixer_proteins.faa`) | Difference (Protein − Nucleotide) |
|---|---|---|---|
| **Complete (`S + D`)** | **99.86%** (696) | **97.99%** (683) | -1.87% (-13) |
| **Complete & Single-Copy (`S`)** | **98.71%** (688) | **77.47%** (540) | -21.24% (-148) |
| **Complete & Duplicated (`D`)** | **1.15%** (8) | **20.52%** (143) | +19.37% (+135) |
| **Fragmented (`F`)** | **0.00%** (0) | **1.29%** (9) | +1.29% (+9) |
| **Missing (`M`)** | **0.14%** (1) | **0.72%** (5) | +0.58% (+4) |
| **Total BUSCO Markers (`N`)** | **697** | **697** | — |

---

## 4. Basic Annotation Summary (`Helixer` + `AGAT`)

Gene models were predicted *ab initio* using `Helixer` (`--lineage fungi`) and summarized using `agat_sp_statistics.pl`.

| Annotation Feature | Value |
|---|---|
| **Total Predicted Genes** | **33,397** (`33,397` mRNAs; `1.0` mRNA/gene) |
| **Mean Gene Length** | **1,620 bp** (range: `108 – 59,092 bp`) |
| **Mean CDS Length** | **1,330 bp** |
| **Mean Exons per Gene** | **2.6** exons/mRNA (`2.4` CDS exons/mRNA; mean exon length: `584 bp`) |
| **Single-Exon Genes** | **13,624** (`40.8%` of total predicted genes) |
| **Mean CDS Intron Length** | **77 bp** |
| **Models with Both 5′ & 3′ UTRs** | **33,099** (`99.1%`) |

---

## 5. Reflection

Nucleotide (`99.86%` complete; `98.71%` single-copy, `1.15%` duplicated) and protein (`97.99%` complete; `77.47%` single-copy, `20.52%` duplicated) `compleasm` results disagree mainly in duplicated models (`+135`) and 13 conserved loci that are intact in DNA but fragmented (`9`) or missing (`4` additional) in predicted proteins. Because those loci are complete in the nucleotide assembly, `hifiasm` successfully reconstructed the underlying sequence; the protein drop indicates that Helixer—running *ab initio* with a `fungi` model and no transcript or protein evidence—occasionally missed divergent stramenopile splice junctions or split multi-exon genes into partial fragments. Structurally, our annotation captures oomycete gene architecture (`1,620 bp` mean gene length, `2.6` exons/gene, `40.8%` single-exon genes), but our `33,397` genes more than double the `14,472` genes reported by Zhou et al. (2026) because Helixer ran on an unmasked `140.38 Mb` assembly containing transposons and unpurged haplotigs. Together, I would use the assembly FASTA (`PvH.asm.bp.p_ctg.fa`), GFF3 (`PvH.asm.bp.p_ctg.gff3`), and proteome (`PvH_helixer_proteins.faa`) to investigate how transposable element density and structural variations drive RxLR and CRN effector cluster expansion across virulence-breaking *P. viticola* isolates.