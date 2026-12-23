# Detailed workflow

Follow a fresh `FULL` run for synthetic donor `demo`. Branches can run in parallel. Paths are relative to `results/`. **Extra** marks files copied only with `publish_intermediates` enabled. **Work only** marks files retained in task directories. You can also [reuse existing results](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Restart-and-Troubleshooting#reuse-completed-stages).

## Prepare the samples and identify germline markers

| Step | Inputs | Outputs |
| --- | --- | --- |
| **1. Prepare alignments** | Samplesheet, indexed single-cell BAMs, matched normal and tumor BAMs or CRAMs, hg38 FASTA | Existing BAMs are reused. **Extra** — converted BAMs and indexes in `alignment/`. The normal header check must pass before raw calling. |
| **2. Call germline variants with GATK HaplotypeCaller** | Normal BAM and reference | **Extra** — 24 chromosome VCFs and the merged `germline/demo_normal.vcf.gz` |
| **3. Select germline markers** | Merged normal VCF and dbSNP | `germline/demo_normal.snps.pass.dp6.vcf.gz` and index. **Extra** — the heterozygous VCF and `demo.germline_sites.tsv` in `germline/` |

## Call variants with Conbase

| Step | Inputs | Outputs |
| --- | --- | --- |
| **4. Prepare Conbase** | Cell IDs, single-cell BAMs and normal BAM | **Extra** — `Params.py`, `cell_names.txt` and `bam_path_file.run.tsv` under `conbase/preparation/` |
| **5. Run Conbase twice** | Prepared alignments, reference and each marker set | `single_cell_mutations.json` and `single_cell_mutations.tsv` under `conbase/calls/` for dbSNP markers and `conbase/het/` for all markers |
| **6. Separate Conbase outputs** | The two Conbase mutation TSVs | `conbase/demo.conbase.normalized.tsv` for combined calls. **Extra** — `conbase/het/demo.conbase_het.tsv` for per-cell read counting |

## Call and filter variants with GATK HaplotypeCaller

| Step | Inputs | Outputs |
| --- | --- | --- |
| **7. Call single cells with HaplotypeCaller (HC)** | Each cell BAM and reference | **Work only** — chromosome calls gathered into one genomic VCF (GVCF) per cell in reference order. **Extra** — `haplotypecaller/gvcf/cell_A.hc.g.vcf.gz` and index |
| **8. Jointly genotype and filter** | Cell GVCFs and the unfiltered normal VCF | **Work only** — `cohort.g.vcf.gz` and `joint.vcf.gz`. **Extra** — `haplotypecaller/subtracted.vcf.gz` |
| **9. Normalize HC calls and select candidates** | Normal-subtracted VCF and cell IDs | `haplotypecaller/demo.hc.normalized.tsv`. **Extra** — `demo.hc_candidates.tsv` and `demo.hc_sites.tsv` in `haplotypecaller/master_table/` |
| **10. Count bulk reads** | HC targets, tumor BAM, normal BAM and reference | **Extra** — `counts/hc_bulk/tumor.counts` and `counts/hc_bulk/normal.counts` |
| **11. Build the HC master table** | HC candidates and both bulk count tables | `haplotypecaller/master_table/demo.hc_master_table.tsv` with cell support, depth and allele fractions |
| **12. Filter candidates using bulk evidence (MT9)** | Master table, blacklist and four depth and allele-fraction limits | `haplotypecaller/master_table/demo.hc_mt9.clean.tsv` |
| **13. Select final candidates using normal reads (HC4K)** | MT9 table, normal BAM and reference | `haplotypecaller/demo.hc4k.tsv`. **Extra** — `haplotypecaller/master_table/demo.hc_mt9.clean_with_normal_stats.tsv` |

## Call variants with SCAN2

| Step | Inputs | Outputs |
| --- | --- | --- |
| **14. Run SCAN2** | Cell BAMs, normal BAM, reference and SCAN2 resources | `scan2/analysis/call_mutations/<sample_id>/scan2_object.rda` and `scan2/object_names.txt` |
| **15. Rescue SCAN2 calls** | SCAN2 objects and sample IDs | `scan2/rescued_muts.txt`. **Extra** — `scan2/scan2.no_indels.refalt.list` |

## Count reads and combine calls

| Step | Inputs | Outputs |
| --- | --- | --- |
| **16. Count reads at each site in every cell** and verify caller and cell IDs with `CHECK_RECOUNT` | Conbase all-marker sites, HC4K sites, SCAN2 sites, cell BAMs and reference | **Extra** — one `.counts` file per cell in each of `counts/conbase/`, `counts/hc4k/` and `counts/scan2/` |
| **17. Normalize SCAN2 calls** | SCAN2 sites and their per-cell counts | `scan2/demo.scan2.normalized.tsv`. **Extra** — `scan2/var_presence.tsv` |
| **18. Combine calls by cell** | Normalized Conbase, HC and SCAN2 tables | **Combined variant calls** in `consensus/demo.consensus_or.tsv` plus `consensus/demo.missed_by_caller.tsv` and `consensus/demo.summary_metrics.tsv` |

## Build the tree and assign mutations

| Step | Inputs | Outputs |
| --- | --- | --- |
| **19. Select bulk sites** | Matched somatic VCF or supplied `bulk_sites` | From a VCF, `sequoia/demo.bulk_sites.tsv` contains unique PASS biallelic SNVs. A supplied table is used directly. |
| **20. Build tree input matrices** for chromosomes 1–22, X and Y | Per-cell counts from step 16 plus bulk sites recounted in each cell by default | Under `sequoia/input/`, `allcallers_totaldepth.tsv` (NR) and `allcallers_variantdepth.tsv` (NV) |
| **21. Reconstruct the tree** | Total and alternate read depths from step 20 | **Phylogeny** in `sequoia/phylogeny/` with a Newick `*.treefile`, two tree PDFs and `*_assigned_to_branches.txt` |
| **22. Assign variants by source** (on by default) | Tree and single-cell counts for all four sources | Branch counts, variant matches and unique site lists in `sequoia/variant_assignment/` |

The table shows the default `allcallers` run. Compare the [phylogeny modes](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Inputs-and-Parameters#phylogeny-modes) for other site selections. Steps 20 and 22 share the bulk-site recount when both need it. The combined calls from step 18 are independent of tree selection.

[Workflow diagram](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Home) · [Selection rules](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Analysis-Methods) · [Interpret results](https://github.com/zlskidmore/scDNA-phylogeny/wiki/Outputs)
