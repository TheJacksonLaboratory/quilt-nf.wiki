## Making QUILT Reference Haplotypes

```mermaid
flowchart TD
    p0((Sanger SNPs))
    p1((Strain List))
    p2((Reference Genome))

    p3[FILTER_TO_STRAINS]:::process
    p4[MAKE_B6_GENOS]:::process
    p5[MERGE_B6_VCF]:::process
    p6[PHASE_FOUNDER_VCF]:::process
    p7[MAKE_REF_HAPLOTYPES]:::process
    p8[MAKE_QUILT_MAP]:::process
    
    o1((Phased Founder Genotypes)):::output
    o2((IMPUTE2 Haplotype Files)):::output
    o3((Reference SNPs Genetic Map)):::output

    p0 --> p3
    p1 --> p3
    p3 --> p4
    p4 --> p5
    p2 --> p5
    p5 --> p6
    p6 --> p7
    p7 --> p8

    p6 --> o1
    p7 --> o2
    p8 --> o3
    

classDef output fill:#99e4ff,stroke:#000000,stroke-width:5px,color:#000000
classDef process fill:#00A2DC,stroke:#000000,stroke-width:2px,color:#000000

```