# Analysis methods

## How calls and tree candidates differ

The combined table keeps a variant in a cell if **at least one caller** reports it there. This logical OR uses the chromosome, position, reference allele, alternate allele and cell ID to identify a unique call.

For the tree, the workflow selects candidate sites and counts reads at those positions across all cells. Each caller contributes differently.

| Caller | Combined variant calls | Sites considered for the tree |
| --- | --- | --- |
| Conbase | Calls made with dbSNP-restricted markers | Sites called using all heterozygous markers |
| GATK HaplotypeCaller (HC) | Passing single-cell genotypes | Candidates filtered using bulk evidence (HC4K) |
| SCAN2 | Passing or rescued sites with at least 6 reads and 3 alternate reads in the cell | Passing or rescued sites recounted across all cells |

## From alignments to calls

1. **Prepare inputs.** Map alignment sample names to cell IDs. Convert indexed bulk CRAMs to BAMs as needed.
2. **Call germline variants.** Run GATK HaplotypeCaller on the normal across chromosomes 1–22, X and Y. Merge the calls, filter SNPs and select heterozygous markers. Conbase runs twice to produce the two marker-based results above.
3. **Run HaplotypeCaller on each cell.** Call each primary chromosome separately. Group adjacent remaining contigs in reference order. Gather each complete cell in reference order. Verify the gathered cell IDs before joint genotyping, then filter SNPs and remove sites overlapping normal calls.
4. **Run SCAN2.** Use the matched normal and single-cell BAMs, then rescue calls across cells at a target false discovery rate of 1%. SCAN2 uses its own GATK settings, so it runs separately from single-cell HC.

## How HaplotypeCaller sites enter the tree

| Stage | Selection |
| --- | --- |
| Candidates | Require quality by depth of at least 6 and at least two heterozygous cells with depth ≥ 6, alternate reads ≥ 3 and genotype quality ≥ 30. |
| Master table | Count tumor and normal reads. Compute variant allele fraction (VAF) as alternate reads divided by coverage. At qualifying sites, `ncells` includes depth-qualified heterozygotes even with low genotype quality. |
| Filter using bulk evidence (MT9) | Apply the four configured maxima. Exclude blacklisted sites, sites immediately following another candidate, zero coverage in either bulk sample and sites where both samples show all four bases. |
| Normal annotation | Use bam-readcount and pysam to measure allele-specific mapping quality, read support and proper pairing. |
| Select final candidates (HC4K) | Require normal depth > 14 and normal VAF < 0.1. If pysam finds alternate reads in the matched normal, also require an absolute bam-readcount mapping-quality difference < 5 and an alternate proper-pair fraction > 0.9. |

Specify all four MT9 thresholds for each run. HC4K has no fixed site count.

## From sites to a tree

Count total and alternate reads at each selected site in each cell. Before downstream analysis, `CHECK_RECOUNT` verifies that each requested caller has one group of read counts and one output table directory. Each group must contain exactly one result per expected cell. Missing or duplicate results fail the check.

The workflow extracts PASS biallelic SNVs from the matched somatic VCF or uses a supplied site list. By default, it recounts those sites in each cell and merges them with the three callers’ sites. The [phylogeny modes](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters#phylogeny-modes) control which sites enter the total and alternate depth matrices.

Only chromosomes 1–22, X and Y enter the tree. The tree matrix filter accepts chromosome names with or without the `chr` prefix and excludes alternate contigs such as `chr1_KI270707v1_random`.

## How mutations are assigned to branches

After Sequoia and MPBoot build the tree, a separate assignment step checks all four sources by default. A site matches a branch when every cell has coverage and exactly the cells descending from that branch have alternate reads. For example, if cells A and B share a branch, a variant with alternate reads in A and B alone matches that branch when all cells have coverage. A cell with no coverage makes the match uncertain, so the workflow skips that row.

## Software versions

These are the default tools for a WashU `FULL` run. See [nextflow.config](https://github.com/zlskidmore/scDNA-phylogeny/blob/main/nextflow.config) and [washu.config](https://github.com/zlskidmore/scDNA-phylogeny/blob/main/conf/washu.config) for container references.

| Software | Version or commit | Role |
| --- | --- | --- |
| Nextflow | `26.10.9` | Workflow driver |
| Conbase | `01fd54e` with the [WashU patch](https://github.com/zlskidmore/scDNA-phylogeny/blob/main/assets/conbase/washu.patch) | Single-cell mutation calling with two marker sets |
| SCAN2 | `v1.1` | Single-cell calling and rescue. Its Snakemake workflow manages its own GATK steps. |
| GATK | `4.3.0.0` | Germline calling and SNP filtering |
| GATK | `4.5.0.0` | Selection of heterozygous germline SNPs |
| GATK | `4.6.1.0` | Single-cell HaplotypeCaller, gathering, joint genotyping and SNP filtering |
| bam-readcount | `0.8.0-unstable-52-b649c66` | Read counts in bulk samples and single cells |
| Sequoia | `29a62df` | Tree inference with `min_cov=5`, `germline_cutoff=1` and `min_clonal_mut=20` |
| MPBoot | `1.2` | Tree search and bootstrap support |

## Validation status

Synthetic tests check how the workflow runs. Biological validation of a fresh end-to-end run and comparison of scattered versus whole-genome HaplotypeCaller results are pending. See the [validation checklist](https://github.com/zlskidmore/scDNA-phylogeny/blob/main/docs/full.md#dependencies-and-validation).

[Interpret the outputs](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Outputs) · [Workflow diagram](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Home)
