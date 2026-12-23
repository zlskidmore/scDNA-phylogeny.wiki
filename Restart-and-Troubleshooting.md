# Restart and troubleshooting

**If a run failed**, resume it from the same directory. **If you are starting a new run with saved results**, go to [Reuse completed stages](#reuse-completed-stages).

## Resume after a failure

1. From the run directory, use `nextflow log` to identify the run name. Check `driver.log` for console output, `.nextflow.log` for the first failure and the failed task’s `.command.err` for details.
2. Check `bjobs -w` and inspect individual jobs with `bjobs -l JOB_ID`. Confirm the previous driver and any child jobs for this run have stopped.
3. Restore the [launch environment](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Getting-Started). Keep `.nextflow/`, `work/` and the original inputs. Replace the example run name below with the one from `nextflow log`.

```bash
root=/shared/demo
project="$root/scDNA-phylogeny"
cd "$root/runs/demo"
run_name=example_run
nextflow run "$project/main.nf" -profile washu --entry FULL \
    -params-file full.json -resume "$run_name" \
    -ansi-log false -with-trace -with-report \
    > "resume-$(date +%Y%m%d-%H%M%S).log" 2>&1
```

Check the log for cached and submitted tasks. Changes to scripts, inputs or process names can trigger recomputation. For a clean retest, use a new run directory and omit `-resume` and saved inputs such as `gvcf_dir` or `scan2_objects`.

## Failures and retries

After a terminal task failure, the `finish` policy lets active tasks finish before Nextflow exits unsuccessfully. During this time `scdna-status` shows `FINISHING AFTER FAILURE`, then `FAILED`. A successful run that retried an earlier attempt shows `COMPLETED WITH RETRIES`. SCAN2 may keep running for hours. Wait for the driver to exit before resuming. A killed driver or failed SCAN2 master still requires separate recovery.

Check `.nextflow.log` for the first failed task. If `CHECK_RECOUNT` reports missing or duplicate results, compare the caller labels and cell IDs with the requested site lists and samplesheet.

WashU retries HaplotypeCaller up to twice when task logs identify a memory failure. An unexplained exit 137 alone does not trigger a retry. Each pair gives requested memory and Java heap in GB. CPU requests stay the same on retries.

| Caller | Default CPUs | Initial | Retry 1 | Retry 2 |
| --- | --- | --- | --- | --- |
| Germline | 2 | 4 / 3 | 8 / 6 | 16 / 12 |
| Single-cell scatter | 2 | 20 / 16 | 32 / 24 | 64 / 48 |
| Single-cell whole | 4 | 32 / 24 | 48 / 36 | 64 / 48 |

Within the same workflow revision, changing only the SCAN2 job limit, Docker mounts or launcher heap settings keeps completed tasks eligible for reuse. Switching revisions can also invalidate the cache. Keep the original revision for a routine restart.

## Reuse completed stages

Add the relevant keys to `full.json`. Reuse files only when the donor, reference, cell identities and analysis settings match.

| Key | Supply |
| --- | --- |
| `gvcf_dir` | Directory containing `<cell_id>.hc.g.vcf.gz` and its `.tbi` for every cell. Joint calling checks the sample names. |
| `scan2_objects` | Directory containing `<sample_id>/scan2_object.rda` for every cell. This skips the raw SCAN2 master. |
| `bulk_sites` | Bulk site table with CHROM, POS, REF and ALT columns. Takes priority over `bulk_vcf`. |

For `scan2_objects` use `results/scan2/analysis/call_mutations/`. To save per-cell GVCFs for reuse, enable `publish_intermediates` and look in `results/haplotypecaller/gvcf/`. You can add `--publish_intermediates` to a compatible resume while the cache and work files are intact.

To compare [phylogeny modes](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters#phylogeny-modes), keep the same work directory and use `-resume` with a separate output directory for each mode. For example, append `-resume --phylogeny_mode singlecell --outdir results-singlecell` to the original command. This allows reuse of completed counts and keeps assignment reports separate.

## Common problems

| Symptom | What to check |
| --- | --- |
| `scan2: cell 'X' is absent from the samplesheet` | The workflow stops before writing combined calls. Match each caller’s `CELL` values exactly to `cell_id` in the samplesheet, including prefixes. Check the mapping from `sample_id` to `cell_id` and regenerate any mislabeled inputs. |
| Only Conbase normalization starts | Add `--entry FULL`. |
| No PASS SNVs | Use a hard-filtered somatic VCF. FILTER=. means the record has no PASS designation. |
| Normal sample mismatch | Check `normal_sample` against the `SM` field in every normal read group. |
| Incomplete chromosome or cell set | Check the first failed task in `.nextflow.log`. Local `CHECK_SCATTER` tasks verify all 24 germline chromosomes and check that each expected cell has exactly one generated GVCF in both scatter and whole-genome modes. Joint calling requires at least two cells. |
| GVCF sample mismatch | Compare the VCF sample name to `sample_id` and the filename to `cell_id`. |
| Files missing inside Docker | Check both logical and resolved paths in `LSF_DOCKER_VOLUMES`. |

**Native SCAN2 has its own scheduler.** Its child jobs can outlive the Nextflow driver. Nextflow cannot resume individual Snakemake tasks. The optional `scan2_objects.path` file points into `work/` and becomes stale after cleanup. If the object set is incomplete, inspect the master and child logs before retrying. A new master may repeat work.

## Check cell IDs and empty call tables

- For assignment, tree tips must match the filenames of the per-cell count tables without the `.counts` suffix.
- For `REPLAY_CALLERS`, provide a samplesheet with `donor_id`, `cell_id` and `sample_id` when VCF names differ from cell IDs. Replay verifies that all three callers describe the same cells.

- A valid header-only caller table contributes no sites and keeps the cell columns. Check the caller filters if unexpected. Malformed inputs and a final depth matrix without variants still fail.

[Return to the workflow overview](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Home)
