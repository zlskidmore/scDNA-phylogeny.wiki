# Analysis methods

## Three callers, two products

| Caller | OR consensus | Phylogeny |
| --- | --- | --- |
| Conbase | Calls made with dbSNP-restricted markers | Sites called using all heterozygous markers |
| GATK HaplotypeCaller (HC) | Passing single-cell genotypes | HC4K sites selected with bulk evidence |
| SCAN2 | Passing or rescued sites with at least 6 reads and 3 alternate reads in the cell | Passing or rescued sites recounted across all cells |

**OR consensus** means at least one caller supports the same chromosome, position, reference allele, alternate allele and cell. The tree uses quantitative read counts, so it has its own site selection.

## From alignments to calls

1. **Prepare inputs.** Map alignment sample names to cell IDs. Convert indexed bulk CRAMs to BAMs as needed.
2. **Call germline variants.** Run HC on the normal across chromosomes 1–22, X and Y. Merge the calls, filter SNPs and select heterozygous markers. Conbase runs twice to produce the two marker-based results above.
3. **Call single cells.** Call each primary chromosome separately. Group adjacent remaining contigs in reference order. Gather each complete cell in reference order. Verify the gathered cell IDs before joint genotyping, then filter SNPs and remove sites overlapping normal calls.
4. **Run SCAN2.** Use the matched normal and single-cell BAMs, then rescue calls across cells at a target false discovery rate of 1%. SCAN2 uses its own GATK settings, so it runs separately from single-cell HC.

### Comparing HC modes

On WashU, scatter starts at 2 CPUs and 20 GB per task with a 16 GB Java heap. Whole-genome mode (`"sc_hc_mode": "whole"`) uses the historical 4 CPUs, 32 GB, 24 GB heap and GATK default PairHMM threading. Germline calls start at 2 CPUs and 4 GB with a 3 GB heap.

To compare modes, use separate run directories, the same inputs, no `gvcf_dir` and `"publish_intermediates": true`. Compare per-cell GVCF records and downstream calls. Synthetic tests verify orchestration only. Historical equivalence remains unverified.

## How HC sites enter the tree

| Stage | Selection |
| --- | --- |
| Candidates | Require quality by depth of at least 6 and at least two heterozygous cells with depth ≥ 6, alternate reads ≥ 3 and genotype quality ≥ 30. |
| Master table | Count tumor and normal reads. Compute variant allele fraction (VAF) as alternate reads divided by coverage. At qualifying sites, `ncells` includes depth-qualified heterozygotes even with low genotype quality. |
| MT9 | Apply the four configured maxima. Exclude blacklisted sites, sites immediately following another candidate, zero coverage in either bulk sample and sites where both samples show all four bases. |
| Normal annotation | Use bam-readcount and pysam to measure allele-specific mapping quality, read support and proper pairing. |
| HC4K | Require normal depth > 14 and normal VAF < 0.1. If pysam finds alternate reads, also require an absolute bam-readcount mapping-quality difference < 5 and an alternate proper-pair fraction > 0.9. |

MT9 and HC4K are inherited stage names. HC4K has no fixed site count. The original MT9 threshold calculation remains unknown. Record the chosen values with each run.

## From sites to a tree

Recount each caller’s selected sites across cells. Before downstream analysis, `CHECK_RECOUNT` verifies that each requested caller has one group of read counts and one output table directory. Each group must contain exactly one result per expected cell. Missing or duplicate results fail the check.

The workflow extracts PASS biallelic SNVs from the matched somatic VCF or uses a supplied site list. By default, it recounts those sites in each cell and merges them with the three callers’ sites. The [phylogeny modes](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters#phylogeny-modes) control which sites enter the total and alternate depth matrices.

Only chromosomes 1–22, X and Y enter the tree. The workflow accepts chromosome names with or without the `chr` prefix and excludes alternate contigs such as `chr1_KI270707v1_random`.

After Sequoia and MPBoot build the tree, a separate assignment step checks all four sources by default. A site matches a branch when every cell has coverage and exactly the cells descending from that branch have alternate reads. Changing the tree can change these matches.

[Interpret the outputs](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Outputs) · [Workflow diagram](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Home)
