# Getting started on WashU LSF

Use a login node with Git, Nextflow, Java and access to LSF Docker jobs. Run one donor per shared directory. Replace the example paths with locations visible to the compute nodes.

## 1. Prepare the directory

```bash
root=/shared/demo
project="$root/scDNA-phylogeny"
git clone https://github.com/zlskidmore/scDNA-phylogeny.git "$project"
mkdir -p "$root/runs/demo"
cd "$root/runs/demo"
```

Skip the clone if you already have a checkout. Create `full.csv` and `full.json` using [Inputs and parameters](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters). Keep run files outside Git.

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

Use `tail -f nextflow.log` to follow Nextflow and `bjobs -w` to check LSF. Press Ctrl+C to stop following the log. Keep the Nextflow driver running.

[Find results](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Outputs) · [Restart a failed run](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting)
