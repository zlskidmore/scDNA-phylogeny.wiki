# Getting started on WashU LSF

Use one shared run directory per donor. You need Git, access to WashU LSF Docker jobs and the [input files](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters). Replace `/shared/demo` with a path visible on the login and compute nodes.

## 1. Prepare the directory on the login node

```bash
root=/shared/demo
mkdir -p "$root"
project="$root/scDNA-phylogeny"
git clone https://github.com/zlskidmore/scDNA-phylogeny.git "$project"
mkdir -p "$root/runs/demo"
cd "$root/runs/demo"
```

Skip the clone if the checkout exists. Check the version pin and keep the same checkout throughout the run.

```bash
git -C "$project" log -1 --oneline
grep nextflowVersion "$project/nextflow.config"
```

Create `full.csv` and `full.json` in the run directory using [Inputs and parameters](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters). Keep them outside Git.

## 2. Check the Nextflow driver and container mounts

The driver runs Nextflow and submits analysis jobs to LSF. Use [`zlskidmore/nextflow:26.10.9`](https://hub.docker.com/r/zlskidmore/nextflow/tags) with Java 21. Start the driver session with access to the LSF client and shared files at the same paths as the compute nodes.

Inside the driver, confirm that Nextflow reports 26.10.9 and that LSF lists the `general` queue.

```bash
root=/shared/demo
project="$root/scDNA-phylogeny"
cd "$root/runs/demo"
export NXF_SYNTAX_PARSER=v2
nextflow -version
command -v bsub bjobs bkill
bqueues general
```

Each analysis job runs in its own container. In the same shell, make the project, data and run directory visible to those containers. Add mounts for any files outside `$root`.

```bash
resolved=$(realpath "$root")
export LSF_DOCKER_VOLUMES="/opt/thpc:/opt/thpc $root:$root"
if [[ "$resolved" != "$root" ]]; then
    export LSF_DOCKER_VOLUMES="$LSF_DOCKER_VOLUMES $resolved:$resolved"
fi
export LSF_DOCKER_NETWORK=host LSF_DOCKER_IPC=host
```

## 3. Preview and launch

```bash
nextflow run "$project/main.nf" -profile washu --entry FULL \
    -params-file full.json -preview
```

A preview builds the workflow without submitting tasks. It cannot verify the contents of every input or test the containers. After a successful preview, launch the run.

```bash
nextflow run "$project/main.nf" -profile washu --entry FULL \
    -params-file full.json -ansi-log false -with-trace -with-report \
    > driver.log 2>&1
```

**A quiet terminal is expected.** Nextflow runs in the foreground and sends console output to `driver.log`. Keep the driver session alive. [Monitor progress](#4-monitor) with `scdna-status` in a second terminal. Omitting `--entry FULL` runs only Conbase normalization.

## 4. Monitor

In a second terminal, set the same paths and run the status command for a snapshot.

```bash
root=/shared/demo
project="$root/scDNA-phylogeny"
cd "$root/runs/demo"
python3 "$project/bin/scdna-status"
```

To refresh every minute, run

```bash
watch -n 60 python3 "$project/bin/scdna-status"
```

From elsewhere, pass the launch directory as an argument. The utility reads existing logs and the trace, and queries LSF for outstanding jobs. It writes no logs. Ctrl+C stops `watch` and leaves Nextflow running.

| Display | Meaning |
| --- | --- |
| `WAITING` / `SKIPPED` | Registered but awaiting tasks / optional branch omitted at launch |
| `PENDING` / `RUNNING` | LSF has queued / started the task |
| `CACHED` | Reused on resume |
| `RETRY` / `FAIL` | Attempts Nextflow retried / failures without a retry |
| `COMPLETED WITH RETRIES` | The run succeeded after retries |
| `FINISHING AFTER FAILURE` | The run has failed. Let active tasks finish before restarting. |
| `PREVIEW` | Workflow built without running tasks |
| `UNKNOWN` | Available logs or scheduler records cannot confirm the state |

Counts reflect observed attempts. A process can receive more tasks later. SCAN2 reports its own steps separately. The step fraction does not estimate time remaining.

## Which log should I read?

| File in the run directory | When to use it |
| --- | --- |
| `driver.log` | Read the console output from the launch command above. Use `tail -f driver.log` to follow it. |
| `.nextflow.log` | Inspect Nextflow’s detailed event log for the first failure. This hidden file also feeds `scdna-status`. |
| `work/…/.command.err` | Read the failing tool’s error output in its task directory. |

Run `bjobs -w` to check the scheduler. The restart example saves console output to a timestamped `resume-*.log` file.

[Find results](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Outputs) · [Restart a failed run](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting)
