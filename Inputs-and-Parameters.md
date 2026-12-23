# Inputs and parameters

A fresh `FULL` run needs two files. Put one row per single cell in `full.csv`. Put the donor’s bulk samples, reference paths and filtering thresholds in `full.json`. Replace the example paths and thresholds before launch.

## Samplesheet · full.csv

```csv
donor_id,cell_id,cell_type,bam,sample_id
demo,cell_A,HSC,/shared/demo/data/A.bam,library_A
demo,cell_B,MPP,/shared/demo/data/B.bam,library_B
```

Use at least two cells from one donor. Each BAM needs a unique filename without spaces and an adjacent index such as `A.bam.bai`.

| Column | How to fill it in |
| --- | --- |
| `donor_id` | Match the donor in `full.json` on every row. |
| `cell_id` | Use the exact label you want in combined calls, tree tips and branch reports. |
| `cell_type` | Supply a cell type or `unknown`. |
| `bam` | Give the absolute path to the single-cell BAM. |
| `sample_id` | Match the read-group sample name (`SM`) in the BAM. Omit this column if every sample name matches its cell ID. |

In the first row, HaplotypeCaller reads `library_A` from the alignment and the workflow labels its results `cell_A`. Each cell ID and each sample ID must be unique and start with a letter or digit. Dots, underscores and hyphens are also allowed. The cell ID `BULK` is reserved.

## Run settings · full.json

```json
{
  "donor_id": "demo",
  "samplesheet": "/shared/demo/runs/demo/full.csv",
  "normal_bam": "/shared/demo/data/normal.bam",
  "normal_sample": "demo_normal",
  "tumor_cram": "/shared/demo/data/tumor.cram",
  "phylogeny_mode": "allcallers",
  "bulk_vcf": "/shared/demo/data/somatic.hard-filtered.vcf.gz",
  "fasta": "/shared/demo/ref/hg38.fa",
  "dbsnp": "/shared/demo/ref/common.vcf.gz",
  "scan2_resources": "/shared/demo/ref/scan2",
  "hc_mt9_blacklist": "/shared/demo/ref/blacklist.bed.gz",
  "hc_mt9_max_tumor_depth": 150,
  "hc_mt9_max_normal_depth": 100,
  "hc_mt9_max_tumor_vaf": 0.5,
  "hc_mt9_max_normal_vaf": 0.08
}
```

## What to supply

| Setting | Requirement |
| --- | --- |
| `normal_bam` or `cram` | Choose one matched normal alignment. `normal_sample` defaults to `<donor_id>_normal`. |
| `tumor_bam` or `tumor_cram` | Choose one tumor alignment for filtering GATK HaplotypeCaller candidates. BAM and CRAM require adjacent `.bai` and `.crai` indexes respectively. |
| `bulk_vcf` | Matched somatic VCF with explicit PASS calls, or supply `bulk_sites` as a tab-separated table with `CHROM`, `POS`, `REF` and `ALT` columns in that order. See exceptions below. |
| `fasta`, `dbsnp` | Matching hg38 resources. For this example include `hg38.fa.fai`, `hg38.dict` and `common.vcf.gz.tbi`. |
| `scan2_resources` | Supply the directory below for raw SCAN2. The default GATK backend is `native`. |
| `hc_mt9_blacklist` | Plain or gzipped hg38 BED with matching chromosome names. |
| Four `hc_mt9_max_*` values | Set maximum read depth and variant allele fraction (VAF) for each bulk sample. Use positive integer depths and fractions from 0 to 1. Values at the limits pass. There are **no default thresholds**. |
| `outdir` | Optional. Defaults to `results`. |

## Phylogeny modes

Set `phylogeny_mode` in `full.json` or pass `--phylogeny_mode singlecell` on the command line. A site is shared when it appears in both the single-cell candidates and the bulk somatic list. The table shows which sites enter the tree before Sequoia filtering.

| Mode | Single-cell only | Found in both | Bulk only |
| --- | --- | --- | --- |
| `allcallers` (default) | Keep | Keep once | Keep |
| `singlecell` | Keep | Keep once | Drop |
| `exclude_bulk` | Keep | Drop | Drop |

All modes restrict tree matrices to **chromosomes 1–22, X and Y**. This restriction also applies to precomputed depth matrices. Other contigs remain eligible for consensus and variant assignment under their usual rules.

For example, a variant found by SCAN2 and in the bulk VCF is retained by `singlecell` and removed by `exclude_bulk`. All three single-cell callers still run. Every tree uses **single-cell read depths** and the combined variant calls stay unchanged.

`variant_assignment` defaults to `true`. After reconstruction it checks all four sources against the tree, regardless of mode. In `FULL`, you can omit both `bulk_vcf` and `bulk_sites` only with `"phylogeny_mode": "singlecell"` and `"variant_assignment": false`. HaplotypeCaller filtering still needs the tumor and normal alignments.

## Optional settings

Omit these keys to accept the defaults. Scheduling limits apply separately to each run.

| Key | Default | Effect |
| --- | --- | --- |
| `scan2_joblimit` | `100` | Maximum outstanding Snakemake child jobs. Each can use multiple slots. |
| `scan2_master_cpus` | `4` | CPUs for the SCAN2 parent job |
| `sc_hc_max_forks` | `25` | Concurrent GATK HaplotypeCaller tasks across all cells |
| `sc_hc_cpus` | `2` | CPUs per single-cell scatter task. Whole-genome mode uses four. |
| `sc_hc_mode` | `"scatter"` | Use `"whole"` for one call per cell instead of chromosome tasks. |
| `publish_intermediates` | `false` | Set to `true` for extra copies in `results/`, including GVCFs and converted BAMs. |
| `scan2_gatk` | `"native"` | Keep SCAN2’s own GATK scheduling. The `"nextflow"` backend is experimental. |

See [WashU memory and CPU requests](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting#failures-and-retries) for initial and retry settings. To compare HaplotypeCaller modes, use the same inputs in separate run directories, omit `gvcf_dir` and set `"publish_intermediates": true`. Compare per-cell GVCF records and downstream calls.

Every read group in the matched normal must have one `SM` matching `normal_sample`. This early header check covers the normal alignment only. Verify the cell sample names before launch. The workflow checks them later against GVCFs and SCAN2 objects. See [recovery](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting) before changing settings on a resumed run.

The [table of saved results](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting#reuse-completed-stages) lists the inputs you can reuse in `FULL`.

## SCAN2 resource directory

```text
scan2/
├── common_all_20180418.vcf
├── common_all_20180418.vcf.idx
├── all_sequences.6Mbp.bed
├── genetic_map_hg38_withX.txt.gz
└── eagle_1000g_panel/
```

[Launch the workflow](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Getting-Started) · [Reuse existing results](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting)
