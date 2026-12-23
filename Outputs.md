# Outputs

Start in `results/` unless you set a different `outdir`. The examples use the synthetic donor `demo`.

With `-resume`, both cached and newly computed results overwrite matching files in the output directory. Files the current run skips may remain from an earlier run. To compare thresholds side by side, use a separate `--outdir` for each run.

## Which callers agree?

Open `consensus/demo.consensus_or.tsv`. Each row describes a variant in one cell. A caller flag of 1 indicates support.

| CELL | from_conbase | from_scan2 | from_hc |
| --- | --- | --- | --- |
| cell_A | 1 | 0 | 1 |

Here Conbase and HC support the call. A zero means that caller did not report a passing call. It does not establish that the variant is absent.

## Where is the tree?

Look in `sequoia/phylogeny/`. Match files by their endings.

| File ending | Use |
| --- | --- |
| `tree_with_branch_length.pdf` | Inspect inferred branch lengths |
| `tree_with_equal_branch_length.pdf` | Compare branching structure |
| `for_MPBoot.fa.treefile` | Load the Newick tree in another viewer |
| `assigned_to_branches.txt` | Find mutations assigned to each branch |

## How do I check the evidence?

In `sequoia/input/`, compare the same site and cell across the two matrices.

- `allcallers_totaldepth.tsv` gives total read depth (NR).
- `allcallers_variantdepth.tsv` gives alternate read depth (NV).

NR = 12 and NV = 0 means none of 12 reads support the alternate allele. NR = 0 and NV = 0 means no coverage.

Matrix and tree filenames include the selected mode. Replace `allcallers` with `singlecell` or `exclude_bulk` for those runs.

## Which sources support each branch?

By default, `sequoia/variant_assignment/` contains `clade_and_tips_counts.all_dedup.tsv` for branch totals, `variants_by_source.tsv` for individual matches and `merged.uniq.refalt.list` for unique sites. These reports evaluate all four sources even when the tree uses fewer. Compare branches across runs by descendant cells, since branch IDs can change.

## What FULL publishes by default

| Directory | Files to keep |
| --- | --- |
| `germline/` | `demo_normal.snps.pass.dp6.vcf.gz` and its index |
| `conbase/` | Statistics and mutation tables in `calls/` and `het/`, plus normalized calls |
| `haplotypecaller/` | Normalized HC calls and HC4K sites |
| `haplotypecaller/master_table/` | HC master table and clean MT9 table |
| `scan2/` | `analysis/call_mutations/<sample_id>/scan2_object.rda`, `object_names.txt`, rescued mutations and normalized calls |
| `consensus/` | `demo.consensus_or.tsv`, `demo.missed_by_caller.tsv` and `demo.summary_metrics.tsv` |
| `sequoia/` | Bulk sites, paired depth matrices, phylogeny and variant assignment reports |

Only generated products appear here. Supplied checkpoints stay in their original locations. Consensus TSVs use Unix line endings. Conbase publishes the dbSNP branch under `calls/` and the all-heterozygote branch under `het/`.

## Keeping intermediate files

Set `"publish_intermediates": true` in `full.json` to also copy converted alignments, germline intermediates, per-cell GVCFs, read counts and annotated MT9. The default is `false`. Standalone entry points retain their usual outputs.

This setting controls publication only. It leaves `work/` intact and does not remove earlier copies. Keep `work/` and `.nextflow/` for [recovery](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting).
