# Inputs and parameters

The examples below describe a fresh `FULL` run. Replace the synthetic files and thresholds before launching.

## Samplesheet · full.csv

```csv
donor_id,cell_id,cell_type,bam,sample_id
demo,cell_A,HSC,/shared/demo/data/A.bam,library_A
demo,cell_B,MPP,/shared/demo/data/B.bam,library_B
```

Use at least two cells from one donor. For native SCAN2, use BAM basenames without spaces. Each BAM needs a unique basename and an adjacent `.bam.bai` index. Use a unique `cell_id` for results and a unique `sample_id` matching the BAM read-group `SM`. Both IDs must start with a letter or digit and may also contain dots, underscores and hyphens. The cell ID `BULK` is reserved. Omit `sample_id` when both IDs match. Keep bulk alignments out of the CSV.

Choose the exact `cell_id` you want in the consensus, tree tips and assignment reports. Prefixes are preserved. The workflow checks each reported cell against the samplesheet, and a caller can have zero calls for a cell.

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
| `tumor_bam` or `tumor_cram` | Choose one tumor alignment for the HC master table. BAM and CRAM require adjacent `.bai` and `.crai` indexes respectively. |
| `bulk_vcf` | Matched somatic VCF with explicit PASS calls, or supply `bulk_sites`. See exceptions below. |
| `fasta`, `dbsnp` | Matching hg38 resources. For this example include `hg38.fa.fai`, `hg38.dict` and `common.vcf.gz.tbi`. |
| `scan2_resources` | Supply the directory below for raw SCAN2. The default GATK backend is `native`. |
| `hc_mt9_blacklist` | Plain or gzipped hg38 BED with matching chromosome names. |
| Four `hc_mt9_max_*` values | Inclusive limits for tumor and normal. Use positive integer depths and VAF fractions from 0 to 1. There are **no default thresholds**. |
| `outdir` | Optional. Defaults to `results`. |

## Phylogeny modes

Set `phylogeny_mode` in `full.json` or pass `--phylogeny_mode singlecell` on the command line. The table shows which sites enter the tree matrices before Sequoia filtering.

| Mode | Single-cell only | Found in both | Bulk only |
| --- | --- | --- | --- |
| `allcallers` (default) | Keep | Keep once | Keep |
| `singlecell` | Keep | Keep once | Drop |
| `exclude_bulk` | Keep | Drop | Drop |

All modes restrict tree matrices to **chromosomes 1–22, X and Y**. This restriction also applies to precomputed depth matrices. Other contigs remain eligible for consensus and variant assignment under their usual rules.

Choose `singlecell` to keep every eligible site independently selected by a single-cell caller, even when the bulk VCF also contains it. All three single-cell callers still run. Every tree uses **single-cell read depths** and the OR consensus stays unchanged.

`variant_assignment` defaults to `true`. After reconstruction it checks all four sources against the tree, regardless of mode. In `FULL`, you can omit both `bulk_vcf` and `bulk_sites` only with `"phylogeny_mode": "singlecell"` and `"variant_assignment": false`. HC filtering still needs the tumor and normal alignments.

## Optional settings

Omit these keys to accept the defaults. Scheduling limits apply separately to each run.

| Key | Default | Effect |
| --- | --- | --- |
| `scan2_joblimit` | `100` | Maximum outstanding Snakemake child jobs. Each can use multiple slots. |
| `scan2_master_cpus` | `4` | CPUs for the SCAN2 parent job |
| `sc_hc_max_forks` | `25` | Concurrent single-cell HC tasks across all cells |
| `sc_hc_cpus` | `2` | CPUs per single-cell scatter task. Whole-genome mode uses four. |
| `sc_hc_mode` | `"scatter"` | Use `"whole"` for one call per cell instead of chromosome tasks. |
| `publish_intermediates` | `false` | Set to `true` for extra copies in `results/`, including GVCFs and converted BAMs. |
| `scan2_gatk` | `"native"` | Keep SCAN2’s own GATK scheduling. The `"nextflow"` backend is experimental. |

Every read group in the matched normal must have one `SM` matching `normal_sample`. This early header check covers the normal alignment only. Verify the cell sample names before launch. The workflow checks them later against GVCFs and SCAN2 objects. See [recovery](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting) before changing settings on a resumed run.

The [checkpoint table](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting#reuse-completed-stages) lists the inputs you can reuse in `FULL`.

## SCAN2 resource directory

```text
scan2/
├── common_all_20180418.vcf
├── common_all_20180418.vcf.idx
├── all_sequences.6Mbp.bed
├── genetic_map_hg38_withX.txt.gz
└── eagle_1000g_panel/
```

[Launch the workflow](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Getting-Started) · [Use existing checkpoints](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting)
