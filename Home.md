## Version 1 workflow

The Nextflow `FULL` workflow analyzes one donor at a time. The **OR consensus** lists variants called in each cell by at least one caller. The **phylogeny** shows how cells are related and assigns mutations to branches.

## Workflow diagram

```mermaid
flowchart TD
    N[Bulk normal] --> G[Germline HaplotypeCaller]
    G -->|Heterozygous markers| C[Conbase]
    N --> C
    S[Single-cell BAMs] --> C
    S --> H[Single-cell HC and joint genotyping]
    G -->|Subtract normal sites| H
    S --> A[SCAN2 and rescue]
    N --> A
    H -->|Candidate sites| M[HC master table]
    B[Bulk tumor] --> M
    N --> M
    M --> F[MT9 filtering and normal annotation]
    F --> K[HC4K sites]
    C -->|All heterozygous markers| R[Recount sites in every cell]
    K --> R
    S --> R
    A -->|Rescued and passing sites| R
    C -->|dbSNP markers| O[OR consensus]
    H -->|Normalized HC calls| O
    R -->|Normalized SCAN2 calls| O
    V[Bulk somatic VCF] -->|Exclude PASS SNVs| D[Total and alternate depth matrices]
    R --> D
    D --> T[Sequoia and MPBoot]
    T --> P[Cell tree and branch mutations]
    classDef result fill:#d9f3e8,stroke:#217354,color:#123d2d
    class O,P result
```

## Primary inputs

For a fresh run, supply a donor ID, a samplesheet with at least two indexed single-cell BAMs, indexed bulk normal and tumor alignments (BAM or CRAM), and a matched, hard-filtered somatic VCF. The workflow converts bulk CRAMs to BAMs as needed.

Reference inputs include the indexed hg38 FASTA and sequence dictionary, dbSNP, SCAN2 resources and the hg38 blacklist. Set the maximum depth and variant allele fraction (VAF) separately for tumor and normal. These four MT9 thresholds are analysis-specific.

## Steps and outputs

| Step | What happens | Primary output |
| --- | --- | --- |
| 1. Prepare inputs | Validate cell and alignment IDs and prepare bulk alignments. | Indexed BAMs and cell metadata |
| 2. Call germline variants | Call the normal by chromosome, merge variants and select heterozygous SNPs. | Normal VCF and marker lists with and without dbSNP restriction |
| 3. Run Conbase | Use dbSNP-restricted markers for consensus and all heterozygous markers for the tree. | Per-cell calls and a separate tree site list |
| 4. Run HaplotypeCaller (HC) | Call each cell, genotype jointly, filter SNPs and remove sites overlapping the normal VCF. | Per-cell GVCFs, normalized calls and candidate sites |
| 5. Build the HC master table | Count tumor and normal reads at candidate sites. | Cell support, coverage, base counts and VAFs |
| 6. Select HC4K sites | Apply MT9 filters, annotate normal read mapping and pairing, then select sites for the tree. | Annotated MT9 table and HC4K site list |
| 7. Run SCAN2 | Call mutations in the cells using the matched normal and rescue calls across cells. | Per-cell objects and passing or rescued SNVs |
| 8. Recount and combine | Recount each caller’s sites in every cell. Combine normalized SCAN2, HC and Conbase calls by variant and cell. | Per-cell count tables and OR consensus |
| 9. Build depth matrices | Merge caller depths and exclude matching PASS biallelic SNVs from the bulk VCF. | Total depth (NR) and alternate depth (NV) by site and cell |
| 10. Reconstruct the tree | Sequoia and MPBoot infer the phylogeny from NR and NV. | Newick tree, PDF plots and mutation-to-branch assignments |

## Where to find results

Under the default `results/` directory, start with `consensus/<donor>.consensus_or.tsv` for caller agreement and `sequoia/phylogeny/` for the tree and branch assignments. The input matrices are in `sequoia/input/`. Bulk exclusion applies only to the tree branch.

[Run the workflow](https://github.com/zlskidmore/scDNA-phylogeny/blob/main/docs/full.md) · [Resume from checkpoints](https://github.com/zlskidmore/scDNA-phylogeny/blob/main/docs/recovery.md) · [Methods and validation](https://github.com/zlskidmore/scDNA-phylogeny/blob/main/docs/downstream.md)
