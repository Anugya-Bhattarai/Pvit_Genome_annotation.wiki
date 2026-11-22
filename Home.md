# Genome Assembly and Annotation Lab Notebook Wiki

Your Name: ANUGYA BHATTARAI

Server: ISAAC-NG

Repository URL: https://github.com/Anugya-Bhattarai/EPP622-2026-GenomeAssemblyAnnotation/wiki

## Organism Selection & Literature Reference

* **Species & Isolate:** *Plasmopara viticola* (grapevine downy mildew causal agent; heterothallic diploid oomycete, $2n = 2x = 34$, 17 chromosomes), isolate **PvH** (collected from *Vitis vinifera* cv. 'Red Globe')
* **Publication Citation:**
  > Zhou, L., Cui, S., Zhang, H., Kong, F., Wang, Q., Wang, Z., Zhou, Y., Li, S., Du, F., Huang, X., & Liu, Y. (2026). Complete genomes of grapevine downy mildew reveal effector cluster evolution driven by complex structural variations. *Horticulture Research*, 13(6), uhag073. https://doi.org/10.1093/hr/uhag073
* **Data Accessions:**
  * **PacBio Sequel II HiFi Long-Read Run ID:** `SRR30183081`
  * **BioProject:** `PRJNA1145503`
* **Hi-C data:** No Hi-C reads are publicly available for isolate PvH under this BioProject/SRA as of Nov 2026, so the assembly uses HiFi reads only.(https://www.ncbi.nlm.nih.gov/sra/SRR30183081)
* **Published Reference Genome Metrics (Zhou et al., 2026 — PvH):**
  * **Ploidy:** Diploid ($2n = 2x = 34$)
  * **Haploid Genome Size:** `115.3 Mb`
  * **Assembly Contiguity:** `17` chromosome-level scaffolds (14 telomere-to-telomere; ~`6.8 Mb` mean chromosome length)
  * **GC Content:** `44.8%` (chromosome range: `44.1%–46.1%`)
  * **Annotated Protein-Coding Genes:** `14,472`

## Setup

Create project directory structure on ISAAC-NG and organize raw sequencing reads.

```bash
# Navigate to project directory
cd /lustre/isaac24/proj/UTK0505/abhatt18/module3/test3

# Create main directory structure for the genome assembly and annotation project
mkdir -p final_project_pvit/{raw_data,analysis}
cd final_project_pvit

# Download PacBio HiFi long reads (SRR30183081) into raw_data/
# 1. Go to your raw_data folder
cd /lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/raw_data

# 2. Load NCBI's download tool
module load sra-tools

# 3. Download and unpack the PvH HiFi reads 
fasterq-dump --threads 8 SRR30183081

# 4. Compress the FASTQ file so it's ready for the next step
pigz -p 8 SRR30183081.fastq || gzip SRR30183081.fastq

# Stored as: /lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/raw_data/SRR30183081.fastq.gz
```

## Step 1: Long-Read Quality Control and Trimming (fastplong)

In `final_project_pvit/analysis`:

```bash
mkdir -p 01_fastplong/outfiles
cd 01_fastplong

# Symbolically link raw HiFi FASTQ reads
ln -s ../../raw_data/SRR30183081.fastq.gz .

nano fastplong.sh
```

In `fastplong.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=fastplong_PvH
#SBATCH --account=ACF-UTK0011
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=02:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

# Run adapter/quality filtering and generate HTML/JSON QC reports on PacBio HiFi reads
fastplong \
  -i SRR30183081.fastq.gz \
  -o SRR30183081.trimmed.fastq.gz \
  --thread 8 \
  --html SRR30183081.fastplong-report.html \
  --json SRR30183081.fastplong-report.json
```

Submit job:

```bash
sbatch fastplong.sh
```

### Results

* **Trimmed HiFi reads path:** `/lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/analysis/01_fastplong/SRR30183081.trimmed.fastq.gz`
* **QC report path:** `/lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/analysis/01_fastplong/SRR30183081.fastplong-report.html`

## Step 2: De Novo Genome Assembly (hifiasm)

In `final_project_pvit/analysis`:

```bash
mkdir -p 02_hifiasm/outfiles
cd 02_hifiasm

nano hifiasm.sh
```

In `hifiasm.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=hifiasm_PvH
#SBATCH --account=ACF-UTK0011
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=64G
#SBATCH --time=06:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

# Assemble diploid P. viticola PvH genome from trimmed PacBio HiFi reads
hifiasm \
  -o PvH.asm \
  -t 16 \
  --n-hap 2 \
  ../01_fastplong/SRR30183081.trimmed.fastq.gz

# Convert primary contig GFA graph to FASTA format
awk '/^S/{print ">"$2;print $3}' PvH.asm.bp.p_ctg.gfa > PvH.asm.bp.p_ctg.fa
```

Submit job:

```bash
sbatch hifiasm.sh
```

### Results

* **Primary assembly FASTA path:** `/lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/analysis/02_hifiasm/PvH.asm.bp.p_ctg.fa`

## Step 3: Assembly Evaluation (BBMap + compleasm)

In `final_project_pvit/analysis`:

```bash
mkdir -p 03_assembly_qc/outfiles
cd 03_assembly_qc

nano assembly_qc.sh
```

In `assembly_qc.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=asm_qc_PvH
#SBATCH --account=ACF-UTK0011
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=02:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

# 1. Contiguity and base composition statistics with BBMap stats.sh
stats.sh in=../02_hifiasm/PvH.asm.bp.p_ctg.fa > PvH.asm.bp.p_ctg.stats.txt

# 2. Nucleotide completeness evaluation with compleasm (stramenopiles_odb12, N=697)
compleasm run \
  -a ../02_hifiasm/PvH.asm.bp.p_ctg.fa \
  -o PvH.asm.bp.p_ctg.COMPLEASM \
  -l stramenopiles_odb12 \
  -t 8
```

Submit job and inspect outputs:

```bash
sbatch assembly_qc.sh

cat PvH.asm.bp.p_ctg.stats.txt
cat PvH.asm.bp.p_ctg.COMPLEASM/summary.txt
```

### Results

* **BBMap contiguity stats path:** `/lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/analysis/03_assembly_qc/PvH.asm.bp.p_ctg.stats.txt`
* **Nucleotide `compleasm` summary path:** `/lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/analysis/03_assembly_qc/PvH.asm.bp.p_ctg.COMPLEASM/summary.txt`

#### Reference vs. De Novo Assembly Comparison

| Metric | Published Reference (Zhou et al., 2026: PvH) | My Assembly (`PvH.asm.bp.p_ctg.fa`) |
| --- | --- | --- |
| **Ploidy & Karyotype** | Heterothallic diploid ($2n = 2x = 34$; 17 chromosomes) | Diploid (`hifiasm --n-hap 2`, primary contigs) |
| **Total Assembly Size** | `115.3 Mb` | `140.38 Mb` (`140,382,909 bp`; `0.000%` gaps) |
| **Total Contigs / Scaffolds** | `17` chromosome-level scaffolds | `612` contigs (`20` contigs $\ge 1\text{ Mb}$ spanning `115.02 Mb`) |
| **Contig N50 / L50** | Chromosome-scale (~`6.8 Mb` mean chromosome size) | `5.56 Mb` (`5,558,000 bp`) / `L50 = 10` |
| **Contig N90 / L90** | — | `53.29 Kb` / `L90 = 99` |
| **Max Contig Length** | — | `14.23 Mb` (`14,230,008 bp`) |
| **Contigs > 50 KB** | — | `111` (`90.45%` of assembly) |
| **GC Content** | `44.8%` | `46.00%` |
| **Nucleotide `compleasm` (`S + D`)** | Chromosome-scale reference | `99.86%` (`696 / 697`; `S: 98.71%`, `D: 1.15%`, `F: 0.00%`, `M: 0.14%`) |
| **Protein-Coding Genes** | `14,472` | `33,397` (*ab initio* Helixer, unmasked) |

Because no public Hi-C data were available, hifiasm was run in HiFi-only mode. As a result, the primary assembly is not phased into haplotypes and is not scaffolded to chromosome scale. 
## Step 4: Structural Genome Annotation (Helixer)

In `final_project_pvit/analysis`:

```bash
mkdir -p 04_helixer/outfiles
cd 04_helixer

# Copy/link primary contigs for Helixer annotation
cp ../02_hifiasm/PvH.asm.bp.p_ctg.fa PvH.asm.bp.p_ctg.fasta

nano helixer.sh
```

In `helixer.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=helixer_PvH
#SBATCH --account=ACF-UTK0011
#SBATCH --partition=campus-gpu
#SBATCH --qos=campus-gpu
#SBATCH --gres=gpu:1
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

# Run ab initio deep-learning gene prediction using the fungi lineage model
Helixer.py \
  --lineage fungi \
  --fasta-path PvH.asm.bp.p_ctg.fasta \
  --species Plasmopara_viticola_PvH \
  --gff-output-path PvH.asm.bp.p_ctg.gff3
```

Submit job:

```bash
sbatch helixer.sh
```

### Results

* **Helixer annotation GFF3 path:** `/lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/analysis/04_helixer/PvH.asm.bp.p_ctg.gff3`

## Step 5: Annotation Evaluation & Structural Summary (compleasm + AGAT)

In `final_project_pvit/analysis`:

```bash
mkdir -p 05_annotation_qc/outfiles
cd 05_annotation_qc

nano annotation_qc.sh
```

In `annotation_qc.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=annot_qc_PvH
#SBATCH --account=ACF-UTK0011
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=02:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

# 1. Extract predicted protein sequences from Helixer GFF3 and assembly FASTA
gffread \
  ../04_helixer/PvH.asm.bp.p_ctg.gff3 \
  -g ../02_hifiasm/PvH.asm.bp.p_ctg.fa \
  -y PvH_helixer_proteins.faa

# 2. Evaluate predicted proteome completeness with compleasm in protein mode
compleasm protein \
  -p PvH_helixer_proteins.faa \
  -l stramenopiles_odb12 \
  -t 8 \
  -o PvH_helixer_proteins.COMPLEASM

# 3. Compute structural gene and exon summary statistics with AGAT
agat_sp_statistics.pl \
  --gff ../04_helixer/PvH.asm.bp.p_ctg.gff3 \
  -o PvH_agat_stats.txt
```

Submit job and inspect summary outputs:

```bash
sbatch annotation_qc.sh

cat PvH_helixer_proteins.COMPLEASM/summary.txt
cat PvH_agat_stats.txt
```

### Results

* **Predicted proteins FASTA path:** `/lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/analysis/05_annotation_qc/PvH_helixer_proteins.faa`
* **Protein `compleasm` summary path:** `/lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/analysis/05_annotation_qc/PvH_helixer_proteins.COMPLEASM/summary.txt`
* **AGAT annotation statistics path:** `/lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit/analysis/05_annotation_qc/PvH_agat_stats.txt`

#### Nucleotide vs. Protein Completeness Comparison (`compleasm` - `stramenopiles_odb12`, $N = 697$)

| `compleasm` Category | Nucleotide Mode (`PvH.asm.bp.p_ctg.fa`) | Protein Mode (`PvH_helixer_proteins.faa`) | Difference (Protein − Nucleotide) |
| --- | --- | --- | --- |
| **Complete (`S + D`)** | `99.86%` (696) | `97.99%` (683) | `-1.87%` (-13) |
| **Complete & Single-Copy (`S`)** | `98.71%` (688) | `77.47%` (540) | `-21.24%` (-148) |
| **Complete & Duplicated (`D`)** | `1.15%` (8) | `20.52%` (143) | `+19.37%` (+135) |
| **Fragmented (`F`)** | `0.00%` (0) | `1.29%` (9) | `+1.29%` (+9) |
| **Missing (`M`)** | `0.14%` (1) | `0.72%` (5) | `+0.58%` (+4) |
| **Total BUSCO Markers (`N`)** | `697` | `697` | — |

#### Basic Annotation Summary (`AGAT` on `PvH.asm.bp.p_ctg.gff3`)

| Annotation Feature | Value |
| --- | --- |
| **Total Predicted Genes** | `33,397` (`33,397` mRNAs; `1.0` mRNA/gene) |
| **Mean Gene Length** | `1,620 bp` (range: `108 – 59,092 bp`) |
| **Mean CDS Length** | `1,330 bp` |
| **Mean Exons per Gene** | `2.6` exons/mRNA (`2.4` CDS exons/mRNA; mean exon length: `584 bp`) |
| **Single-Exon Genes** | `13,624` (`40.8%` of all predicted genes) |
| **Mean CDS Intron Length** | `77 bp` |
| **Models with Both 5′ & 3′ UTRs** | `33,099` (`99.1%`) |

## Directory structure

From `final_project_pvit` that holds all analysis outputs (`tree .`):

```text
/lustre/isaac24/proj/UTK0505/abhatt18/module3/test3/final_project_pvit$ tree -L 3 .
.
├── analysis
│   ├── 01_fastplong
│   │   ├── fastplong.sh
│   │   ├── outfiles
│   │   ├── SRR30183081.fastplong-report.html
│   │   ├── SRR30183081.fastplong-report.json
│   │   ├── SRR30183081.fastq.gz -> ../../raw_data/SRR30183081.fastq.gz
│   │   └── SRR30183081.trimmed.fastq.gz
│   ├── 02_hifiasm
│   │   ├── hifiasm.sh
│   │   ├── outfiles
│   │   ├── PvH.asm.bp.p_ctg.fa
│   │   └── PvH.asm.bp.p_ctg.gfa
│   ├── 03_assembly_qc
│   │   ├── assembly_qc.sh
│   │   ├── outfiles
│   │   ├── PvH.asm.bp.p_ctg.COMPLEASM
│   │   └── PvH.asm.bp.p_ctg.stats.txt
│   ├── 04_helixer
│   │   ├── helixer.sh
│   │   ├── outfiles
│   │   ├── PvH.asm.bp.p_ctg.fasta
│   │   └── PvH.asm.bp.p_ctg.gff3
│   └── 05_annotation_qc
│       ├── annotation_qc.sh
│       ├── outfiles
│       ├── PvH_agat_stats.txt
│       ├── PvH_helixer_proteins.COMPLEASM
│       └── PvH_helixer_proteins.faa
└── raw_data
    └── SRR30183081.fastq.gz
```

## Final Project Reflection

> Where do your nucleotide and protein compleasm results disagree? What does a gene that is complete at the nucleotide level but missing or fragmented at the protein level tell you — about your assembly, about Helixer, or about both?

Nucleotide (99.86% complete; 98.71% single-copy, 1.15% duplicated) and protein (97.99% complete; 77.47% single-copy, 20.52% duplicated) compleasm results disagree mainly in duplicated models (+135) and in 13 conserved orthologs that are intact at the DNA level (99.86%) but fragmented (9) or missing (4 additional) in the predicted protein (97.99%). When a conserved gene is complete in the nucleotide assembly yet missing or fragmented in the predicted proteins, it indicates that hifiasm accurately reconstructed the underlying genomic sequence but the loss might have occurred during gene prediction. Because Helixer ran ab initio using a fungi model without RNA-seq or protein homology evidence and because Plasmopara viticola is a stramenopile oomycete evolutionarily distant from true fungi, Helixer might have split large multi-exon BUSCO gene into partial fragments.

> How reasonable does your Helixer annotation look? Use your gene count and structure summary, compared against the published annotation for your species, to support your answer.


The annotation structurally looks pretty comparable with an oomycete gene architecture. The predicted models have a mean gene length of 1,620 bp (mean CDS 1,330 bp), an average of 2.6 exons per gene (2.4 CDS exons), compact introns (77 bp mean CDS intron length), and 40.8% single-exon genes (13,624 / 33,397), which matches the high proportion of intronless genes and effectors characteristic of Peronosporales. However, the total predicted gene count was 33,397, more than doubles the 14,472 protein-coding genes reported in the published PvH reference genome by Zhou et al. (2026). This inflation alongside the '140.38 Mbassembly size versus the115.3 Mbhaploid reference and20.52% protein duplication might be because Helixer ran *ab initio* on an unmasked assembly containing ~45–50% repetitive transposable elements and ~25 Mb` of unpurged heterozygous haplotigs, leading Helixer to predict open reading frames inside transposons and across retained allelic contigs.

> How could you use the assembly and the annotation together in your own research? Be specific about the question you would ask and which output you would actually need.

In my research, the genome assembly would provide me with a high confidence and high quality background to work with. Genome annotation on a good assembly would allow for understanding the functionality involved better. Additionally for my research purpose, I will need to mask the contigs for repeat and run annotations pipeline that are sensitive to gene lengths, higher repeats so that I am able to used them on repeat rich effector regions. This will help me understand how this virulence determining region in the pathogen is changing in the population that I am studying. Which will help me answer questions like what type of selection pressure are these pathogen facing, what does effector gene sharing in the population look like and does this pathogen actually follow the two speed genome structure. Specifically, I would need: (1) the assembly FASTA (PvH.asm.bp.p_ctg.fa) to map repeat densities and serve as the reference for aligning population resequencing reads to detect presence/absence variation and selection signatures ($d_N/d_S$); (2) the annotation GFF3 (PvH.asm.bp.p_ctg.gff3) to measure flanking intergenic distances and test whether virulence genes cluster in repeat-rich, gene-sparse compartments; and (3) the predicted proteome (PvH_helixer_proteins.faa) to screen for signal peptides and conserved effector motifs (such as RxLR and CRN) across isolates.