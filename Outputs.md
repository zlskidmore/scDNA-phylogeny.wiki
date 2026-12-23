# Outputs

Start in `results/` unless you set a different `outdir`. The examples use the synthetic donor `demo`.

## Which callers reported a variant?

Open `consensus/demo.consensus_or.tsv`. Each row represents one variant in one cell. A `1` means the caller reported a passing call. A `0` means it did not, which by itself cannot establish that the variant is absent.

Here are selected columns for the same variant in two cells. `from_hc` refers to GATK HaplotypeCaller.

| CHROM | POS | REF | ALT | CELL | from_conbase | from_scan2 | from_hc |
| --- | --- | --- | --- | --- | --- | --- | --- |
| chr1 | 12345 | A | G | cell_A | 1 | 0 | 1 |
| chr1 | 12345 | A | G | cell_B | 0 | 1 | 0 |

Conbase and HaplotypeCaller reported the variant in `cell_A`. Only SCAN2 reported it in `cell_B`. Both rows qualify because the workflow combines calls with a logical OR. If none of the three callers reports it in a cell, there is no row for that cell and variant.

## Where is the tree?

Look in `sequoia/phylogeny/`. Match files by their endings.

| File ending | Use |
| --- | --- |
| `tree_with_branch_length.pdf` | Inspect inferred branch lengths |
| `tree_with_equal_branch_length.pdf` | Compare branching structure |
| `for_MPBoot.fa.treefile` | Load the Newick tree in another viewer |
| `assigned_to_branches.txt` | See Sequoia’s statistical assignments to branches |

## How do I check the evidence?

In `sequoia/input/`, compare the same site and cell across the two matrices.

- `allcallers_totaldepth.tsv` gives the total number of reads at a site (NR).
- `allcallers_variantdepth.tsv` gives the number of reads supporting the alternate allele (NV).

NR = 12 and NV = 0 means none of 12 reads support the alternate allele. NR = 0 and NV = 0 means no coverage.

Matrix and tree filenames include the selected mode. Replace `allcallers` with `singlecell` or `exclude_bulk` for those runs.

## Which sources support each branch?

After building the tree, the workflow also checks which variants appear in exactly the cells descended from a branch. This separate check includes bulk candidates and all three single-cell sources, even if the tree used fewer sources.

| File under `sequoia/variant_assignment/` | Question |
| --- | --- |
| `clade_and_tips_counts.all_dedup.tsv` | How many variants match each branch or tip? |
| `variants_by_source.tsv` | Which source reported each matching variant? |
| `merged_per_clade_or_tip/*.merged.uniq.refalt.list` | Which distinct variants match one branch or tip? |
| `merged.uniq.refalt.list` | Which distinct variants matched anywhere in the tree? |

Compare branches by their descendant cells. Branch IDs can differ between runs and between these reports and Sequoia.

## What FULL publishes by default

| Directory | Files to keep |
| --- | --- |
| `germline/` | `demo_normal.snps.pass.dp6.vcf.gz` and its index |
| `conbase/` | Statistics and mutation tables in `calls/` and `het/`, plus normalized calls |
| `haplotypecaller/` | HaplotypeCaller calls and filtered candidates (HC4K) |
| `haplotypecaller/master_table/` | Candidate sites with bulk read counts and the filtered table (MT9) |
| `scan2/` | `analysis/call_mutations/<sample_id>/scan2_object.rda`, `object_names.txt`, rescued mutations and normalized calls |
| `consensus/` | `demo.consensus_or.tsv`, `demo.missed_by_caller.tsv` and `demo.summary_metrics.tsv` |
| `sequoia/` | Bulk sites, paired depth matrices, phylogeny and variant assignment reports |

Only generated products appear here. Supplied checkpoints stay in their original locations. Consensus TSVs use Unix line endings. Conbase publishes the dbSNP branch under `calls/` and the all-heterozygote branch under `het/`.

## Keeping intermediate files

On resume, matching files are overwritten. Use a separate `--outdir` for each comparison to avoid mixing results.

Set `"publish_intermediates": true` in `full.json` to also copy converted alignments, germline intermediates, per-cell GVCFs, read counts, annotated MT9 and the presence tables generated during assignment. The default is `false`. Standalone entry points retain their usual outputs.

This setting controls publication only. It leaves `work/` intact and does not remove earlier copies. Keep `work/` and `.nextflow/` for [recovery](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting).
