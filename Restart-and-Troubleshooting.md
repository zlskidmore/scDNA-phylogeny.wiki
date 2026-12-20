# Restart and troubleshooting

## Resume after a failure

1. From the original run directory, check `nextflow log`, `nextflow.log` and the failed task’s `.command.err`.
2. Check `bjobs -w` and inspect individual jobs with `bjobs -l JOB_ID`. Confirm the previous driver and any child jobs for this run have stopped.
3. Restore the [launch environment](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Getting-Started). Keep `.nextflow/`, `work/` and the original inputs. Replace the example run name below with the one from `nextflow log`.

```bash
run_name=example_run
nohup nextflow run "$project/main.nf" -profile washu -entry FULL \
    -params-file full.json -resume "$run_name" \
    -ansi-log false -with-trace -with-report \
    > "resume-$(date +%Y%m%d-%H%M%S).log" 2>&1 &
```

Check the log for cached and submitted tasks. Changes to scripts, inputs or process names can trigger recomputation. For a clean retest, use a new run directory and omit `-resume` and checkpoint settings.

## Reuse completed stages

Add the relevant keys to `full.json`. Use files from the same donor, reference and compatible analysis settings.

| Key | Supply |
| --- | --- |
| `gvcf_dir` | Directory containing `<cell_id>.hc.g.vcf.gz` and its `.tbi` for every cell. Joint calling checks the sample names. |
| `scan2_objects` | Directory containing `<sample_id>/scan2_object.rda` for every cell. This skips the raw SCAN2 master. |
| `hc_annotated` | Normal-annotated MT9 table for HC4K selection. Takes priority over `hc4k_sites`. |
| `hc4k_sites` | Verified HC site table with CHROM, POS, REF and ALT columns. |
| `bulk_sites` | Four-column bulk exclusion table in the same format. Takes priority over `bulk_vcf`. |

To skip the HC master table and MT9 branch, supply an HC checkpoint and omit the tumor alignment, blacklist and four MT9 limits. Keep the single-cell BAMs for other stages.

## Common problems

| Symptom | What to check |
| --- | --- |
| Only Conbase normalization starts | Add `-entry FULL`. |
| No PASS SNVs | Use a hard-filtered somatic VCF. FILTER=. means the record has no PASS designation. |
| GVCF sample mismatch | Compare the VCF sample name to `sample_id` and the filename to `cell_id`. |
| Files missing inside Docker | Check both logical and resolved paths in `LSF_DOCKER_VOLUMES`. |

**Native SCAN2 has its own scheduler.** Its child jobs can outlive the Nextflow driver. Nextflow cannot resume individual Snakemake tasks. After a successful master, `results/scan2/scan2_objects.path` contains the directory to use for `scan2_objects`. If the object set is incomplete, inspect the master and child logs before retrying. A new master may repeat work.

[Return to the workflow overview](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Home)
