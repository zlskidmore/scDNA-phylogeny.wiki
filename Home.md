# scDNA-phylogeny

This Nextflow workflow analyzes one donor at a time. It combines three single-cell DNA variant callers to answer two questions.

| Question | Start here |
| --- | --- |
| Which callers support a variant in a cell? | **OR consensus** in `results/consensus/` |
| How are cells related, and which mutations map to each branch? | **Phylogeny** in `results/sequoia/phylogeny/` |

[Get started](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Getting-Started) · [Prepare inputs](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters) · [Step-by-step files](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Detailed-Workflow) · [Find results](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Outputs)

**Which version am I running?** The default [main branch](https://github.com/zlskidmore/scDNA-phylogeny/tree/main) includes chromosome scatter, curated outputs and `scdna-status`. The separate [hardening branch](https://github.com/zlskidmore/scDNA-phylogeny/tree/hardening) adds early sample validation, memory retries and recovery safeguards. This guide marks those differences.

## How the workflow fits together

```mermaid
flowchart TD
    I[Prepare alignments and references] --> G[Normal germline calls]
    I --> A[Single-cell HC scatter and gather]
    A --> H[Joint genotyping and filtering]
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
    R --> D[Depth matrices]
    V[Bulk somatic VCF] -->|Exclude matching SNVs| D
    D --> T[Sequoia and MPBoot]
    T --> P[Tree and branch mutations]
    classDef result fill:#d9f3e8,stroke:#217354,color:#123d2d
    class O,P result
```

The tree uses read depths at selected sites. A variant can appear in the consensus and be excluded from the tree. See [Analysis methods](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Analysis-Methods) for the selection rules.

All examples in this wiki are synthetic. [Project repository](https://github.com/zlskidmore/scDNA-phylogeny)
