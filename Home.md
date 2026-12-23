# scDNA-phylogeny

How are the cells from one donor related, and which mutations do they share? This Nextflow workflow runs three single-cell variant callers on WashU LSF and builds a lineage tree from read counts in each cell.

[Get started](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Getting-Started) · [Prepare inputs](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters) · [Interpret results](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Outputs)

## How the workflow fits together

```mermaid
flowchart TD
    Cells[Single-cell DNA alignments] --> CB[Conbase]
    Cells --> HC[GATK HaplotypeCaller]
    Cells --> SC[SCAN2]
    CB --> Calls[Combined variant calls]
    HC --> Calls
    SC --> Calls
    CB --> Sites[Select candidate sites]
    HC --> Sites
    SC --> Sites
    Bulk[Bulk somatic variants] --> Sites
    Sites --> Counts[Count reads in each cell]
    Counts --> Tree[Cell lineage tree]
    Counts --> Assign[Assign mutations to branches]
    Tree --> Assign
    classDef result fill:#d9f3e8,stroke:#217354,color:#123d2d
    class Calls,Tree,Assign result
```

**How SCAN2 contributes to combined calls.** At each passing or rescued SCAN2 site, the workflow counts reads in each cell. A cell needs at least 6 total reads and at least 3 supporting the alternate allele for SCAN2 to support that call.

The diagram shows the default run. The matched normal helps identify germline variants. The workflow also uses tumor and normal reads to filter HaplotypeCaller candidates. See the [detailed workflow](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Detailed-Workflow) for the files used at each step.

## Three questions the results answer

| Question | Where to look under `results/` |
| --- | --- |
| Which callers reported a variant in a cell? | **Combined variant calls** in `consensus/` |
| Which cells share a common ancestor? | **Cell lineage tree** in `sequoia/phylogeny/` |
| Which variants match a branch or an individual cell? | **Variant assignment** in `sequoia/variant_assignment/` |

**One passing call is enough.** If only SCAN2 reports a variant in cell A, it still appears in the combined table. The `or` in `consensus_or.tsv` means Conbase **or** GATK HaplotypeCaller **or** SCAN2 reported it.

**The tree uses a separate set of evidence.** Sequoia and MPBoot use single-cell read counts at selected sites. By default, these sites come from the three callers and a supplied bulk somatic variant list. See [how each caller contributes to the combined table and the tree](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Analysis-Methods#how-calls-and-tree-candidates-differ). [Phylogeny modes](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters#phylogeny-modes) change which sites enter the tree without changing the combined calls.

[Analysis methods](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Analysis-Methods) · [Monitor a run](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Getting-Started#4-monitor) · [Restart and troubleshoot](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting) · [Project repository](https://github.com/zlskidmore/scDNA-phylogeny)

All examples use synthetic data.
