# Outputs

Start in `results/` unless you set a different `outdir`. The examples use the synthetic donor `demo`.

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

- `3callersnobulk_totaldepth.tsv` gives total read depth (NR).
- `3callersnobulk_variantdepth.tsv` gives alternate read depth (NV).

NR = 12 and NV = 0 means none of 12 reads support the alternate allele. NR = 0 and NV = 0 means no coverage.

## Intermediate results

| Directory | Contents |
| --- | --- |
| `alignment/` | BAMs generated from CRAMs |
| `germline/` | Normal VCFs and germline markers |
| `conbase/` | Preparation, calls and all-heterozygote results |
| `haplotypecaller/gvcf/` | Newly generated per-cell GVCFs and indexes |
| `haplotypecaller/master_table/` | Candidates, bulk measurements, MT9 sites and normal annotations |
| `haplotypecaller/` | Normalized HC calls and generated HC4K sites |
| `scan2/` | Rescue results, normalized calls and checkpoint information |
| `counts/` | Per-sample read-count tables |
| `sequoia/` | Generated bulk exclusion list, matrices and phylogeny |

A skipped stage may have no published files. Keep the supplied checkpoints and work directory for [recovery](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting).
