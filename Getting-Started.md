# Getting started on WashU LSF

Use a login node with Git, Nextflow, Java and access to LSF Docker jobs. Run one donor per shared directory. Replace the example paths with locations visible to the compute nodes.

## 1. Prepare the directory

```bash
root=/shared/demo
mkdir -p "$root"
project="$root/scDNA-phylogeny"
git clone https://github.com/zlskidmore/scDNA-phylogeny.git "$project"
mkdir -p "$root/runs/demo"
cd "$root/runs/demo"
```

Skip the clone if the checkout exists. Keep its revision unchanged during a run. Check the revision and confirm Nextflow **23.10.0**, the required version.

```bash
export NXF_VER=23.10.0
git -C "$project" log -1 --oneline
nextflow -version
```

Create `full.csv` and `full.json` using [Inputs and parameters](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters). Keep run files outside Git.

## 2. Configure the containers

Run these commands in the same Bash session. Include any additional input locations in the mounts.

```bash
export NXF_HOME="$HOME/.nextflow"
resolved=$(realpath "$root")
export LSF_DOCKER_VOLUMES="/opt/thpc:/opt/thpc $root:$root"
if [[ "$resolved" != "$root" ]]; then
    export LSF_DOCKER_VOLUMES="$LSF_DOCKER_VOLUMES $resolved:$resolved"
fi
export LSF_DOCKER_NETWORK=host LSF_DOCKER_IPC=host
```

## 3. Preview and launch

```bash
nextflow run "$project/main.nf" -profile washu -entry FULL \
    -params-file full.json -preview
```

A preview builds the workflow without submitting tasks. It cannot verify the contents of every input or test the containers. After a successful preview, launch the run.

```bash
nohup nextflow run "$project/main.nf" -profile washu -entry FULL \
    -params-file full.json -ansi-log false -with-trace -with-report \
    > nextflow.log 2>&1 &
```

Always specify `-entry FULL`. The default entry runs only Conbase normalization.

## 4. Monitor

From the run directory, use Python 3.6 or newer to view a snapshot or refresh it every minute.

```bash
python3 "$project/bin/scdna-status"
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
| `UNKNOWN` | Available logs or scheduler records cannot confirm the state |

Counts reflect observed attempts. A process can receive more tasks later. SCAN2 reports its own steps separately. The step fraction does not estimate time remaining.

For errors, inspect `nextflow.log` and `bjobs -w`.

[Find results](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Outputs) · [Restart a failed run](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting)
