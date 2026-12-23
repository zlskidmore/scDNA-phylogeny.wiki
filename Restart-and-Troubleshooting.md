# Restart and troubleshooting

## Resume after a failure

For a run started on Nextflow 23.10.0, keep its original checkout, environment and single-dash `-entry FULL` command. Start a fresh launch directory for 26.10.9. Cross-version cache reuse has not been validated.

1. From the original run directory, check `nextflow log`, `nextflow.log` and the failed task’s `.command.err`.
2. Check `bjobs -w` and inspect individual jobs with `bjobs -l JOB_ID`. Confirm the previous driver and any child jobs for this run have stopped.
3. Restore the [launch environment](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Getting-Started). Keep `.nextflow/`, `work/` and the original inputs. Replace the example run name below with the one from `nextflow log`.

```bash
run_name=example_run
nohup nextflow run "$project/main.nf" -profile washu --entry FULL \
    -params-file full.json -resume "$run_name" \
    -ansi-log false -with-trace -with-report \
    > "resume-$(date +%Y%m%d-%H%M%S).log" 2>&1 &
```

Check the log for cached and submitted tasks. Changes to scripts, inputs or process names can trigger recomputation. For a clean retest, use a new run directory and omit `-resume` and checkpoint settings.

## Failures and retries

After a terminal task failure, the `finish` policy lets active tasks finish before Nextflow exits unsuccessfully. During this time `scdna-status` shows `FINISHING AFTER FAILURE`, then `FAILED`. A successful run that retried an earlier attempt shows `COMPLETED WITH RETRIES`. SCAN2 may keep running for hours. Wait for the driver to exit before resuming. A killed driver or failed SCAN2 master still requires separate recovery.

If a recount task fails while SCAN2 is running, unmatched site lists and counts no longer trigger a second error that aborts SCAN2. The run still fails. Check `.nextflow.log` for the first failed task. If `CHECK_RECOUNT` reports missing or duplicate results, compare the listed caller labels and cell IDs with the requested site lists and samplesheet.

WashU retries HaplotypeCaller up to twice when task logs identify a memory failure. An unexplained exit 137 alone does not trigger a retry. Each pair below gives requested memory and Java heap in GB.

| Caller | Initial | Retry 1 | Retry 2 |
| --- | --- | --- | --- |
| Germline | 4 / 3 | 8 / 6 | 16 / 12 |
| Single-cell scatter | 20 / 16 | 32 / 24 | 64 / 48 |
| Single-cell whole | 32 / 24 | 48 / 36 | 64 / 48 |

Within the same workflow revision, changing only the SCAN2 job limit, Docker mounts or launcher heap settings keeps completed tasks eligible for reuse. Switching revisions can also invalidate the cache. Keep the original revision for a routine restart.

## Reuse completed stages

Add the relevant keys to `full.json`. Use files from the same donor, reference and compatible analysis settings.

| Key | Supply |
| --- | --- |
| `gvcf_dir` | Directory containing `<cell_id>.hc.g.vcf.gz` and its `.tbi` for every cell. Joint calling checks the sample names. |
| `scan2_objects` | Directory containing `<sample_id>/scan2_object.rda` for every cell. This skips the raw SCAN2 master. |
| `bulk_sites` | Bulk site table with CHROM, POS, REF and ALT columns. Takes priority over `bulk_vcf`. |

For `scan2_objects` use the published `results/scan2/analysis/call_mutations/` directory. To retain `results/haplotypecaller/gvcf/` or the annotated MT9 table from a `FULL` run, enable `publish_intermediates`. You can add `--publish_intermediates` to a compatible resume while the cache and work files are intact.

To compare [phylogeny modes](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters#phylogeny-modes), keep the same work directory and use `-resume` with a separate output directory for each mode. For example, append `-resume --phylogeny_mode singlecell --outdir results-singlecell` to the original command. This allows reuse of completed counts and keeps assignment reports separate.

## Common problems

| Symptom | What to check |
| --- | --- |
| Only Conbase normalization starts | Add `--entry FULL`. |
| No PASS SNVs | Use a hard-filtered somatic VCF. FILTER=. means the record has no PASS designation. |
| Normal sample mismatch | Check `normal_sample` against the `SM` field in every normal read group. |
| Incomplete chromosome or cell set | Check the first failed task in `.nextflow.log`. Local `CHECK_SCATTER` tasks verify all 24 germline chromosomes and check that each expected cell has exactly one generated GVCF in both scatter and whole-genome modes. Joint calling requires at least two cells. |
| GVCF sample mismatch | Compare the VCF sample name to `sample_id` and the filename to `cell_id`. |
| Files missing inside Docker | Check both logical and resolved paths in `LSF_DOCKER_VOLUMES`. |

**Native SCAN2 has its own scheduler.** Its child jobs can outlive the Nextflow driver. Nextflow cannot resume individual Snakemake tasks. The optional `scan2_objects.path` file points into `work/` and becomes stale after cleanup. If the object set is incomplete, inspect the master and child logs before retrying. A new master may repeat work.

## Identity and input checks

- If consensus reports an unknown cell, compare the caller’s `CELL` values with the samplesheet’s `cell_id` column. Prefixes must match exactly. For assignment, tree tips must match the filenames of the per-cell count tables without the `.counts` suffix.
- For `REPLAY_CALLERS`, provide a samplesheet with `donor_id`, `cell_id` and `sample_id` when VCF names differ from cell IDs. Replay verifies that all three callers describe the same cells.
- Historical names that collapse two cells into one stop the merge. Resolve the conflicting identifiers before retrying.
- A valid header-only caller table contributes no sites and keeps the cell columns. Check the caller filters if unexpected. Malformed inputs and a final depth matrix without variants still fail.

[Return to the workflow overview](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Home)
