# scDNA-phylogeny

This Nextflow workflow analyzes one donor at a time. It combines three single-cell DNA variant callers to reconstruct cell lineages.

| Question | Start here |
| --- | --- |
| Which callers support a variant in a cell? | **OR consensus** in `results/consensus/` |
| How are cells related? | **Phylogeny** in `results/sequoia/phylogeny/` |
| Which variants from each source match a branch or tip? | **Variant assignment** in `results/sequoia/variant_assignment/` |

[Get started](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Getting-Started) · [Prepare inputs](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters) · [Step-by-step files](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Detailed-Workflow) · [Find results](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Outputs)

These instructions cover strict DSL2 on WashU LSF with Nextflow 26.10.9. Check the version in your checkout’s `nextflow.config` before launching. For a running job, see [Monitor](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Getting-Started#4-monitor) or [Restart and troubleshooting](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting).

## How the workflow fits together

```mermaid
flowchart TD
    I[Prepare alignments and check normal sample] --> G[Call and gather 24 germline chromosomes]
    I --> A[Single-cell HC scatter and gather]
    A -->|Verify all cell GVCFs| H[Joint genotyping and filtering]
    I --> S[SCAN2 and rescue]
    G --> C[Conbase]
    G -->|Subtract normal sites| H
    H --> M[HC master table]
    H -->|Candidate sites| B[Bulk tumor and normal counts]
    B --> M
    M --> F[MT9 and HC4K selection]
    C -->|All heterozygous markers| R[Recount sites in each cell]
    F --> R
    S --> R
    C -->|dbSNP markers| O[OR consensus]
    H -->|Passing calls| O
    R -->|SCAN2 calls| O
    V[Bulk somatic VCF or site list] -->|Default bulk recount| R
    R --> D[Depth matrices by phylogeny mode]
    D --> T[Sequoia and MPBoot]
    T --> P[Tree and branch mutations]
    R --> A[Variant assignment by source]
    T --> A
    classDef result fill:#d9f3e8,stroke:#217354,color:#123d2d
    class O,P,A result
```

By default, `allcallers` uses single-cell read depths at sites from all three callers and the bulk somatic list. Compare the [phylogeny modes](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters#phylogeny-modes) to change which sites enter the tree. A variant can appear in the consensus and be excluded from the tree. See [Analysis methods](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Analysis-Methods) for the selection rules.

All examples in this wiki are synthetic. [Project repository](https://github.com/zlskidmore/scDNA-phylogeny)
