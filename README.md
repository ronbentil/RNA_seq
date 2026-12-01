# Anopheles stephensi RNA-seq analysis workflow after treatment with histamine and serotonin

This analysis workflow was used in a SLURM-based high-performance computing environment. It is not an automated, end-to-end pipeline. File paths, module names, and input patterns must be adapted before use.

It covers adapter trimming, reference-genome indexing, read alignment, alignment-file processing, transcript assembly, and abundance estimation.

## Repository contents

| File | Description |
| --- | --- |
| [Ref_genome_build.txt](Ref_genome_build.txt) | Reference-genome download and HISAT2 index build |
| [Adapter_trimming.sh](Adapter_trimming.sh) | Adapter trimming and read filtering with Trimmomatic |
| [Read_mapping.sh](Read_mapping.sh) | Read alignment with HISAT2 |
| [Transcript_quantification.txt](Transcript_quantification.txt) | SAM-to-BAM conversion, sorting, and indexing with SAMtools |
| [Running_stringtie.txt](Running_stringtie.txt) | Three StringTie scripts (01 assembly, 02 merge, 03 abundance estimation) |

## Workflow

1. Prepare the reference genome and HISAT2 index (`Ref_genome_build.txt`).
2. Trim adapters and filter reads (`Adapter_trimming.sh`).
3. Align trimmed reads to the reference genome (`Read_mapping.sh`).
4. Convert, sort, and index alignment files (`Transcript_quantification.txt`).
5. Assemble transcripts, merge assemblies, and estimate abundances (`Running_stringtie.txt`, scripts 01–03 in order).

## Results

The abundance files from the final stringtie output were converted to csv and transferred via FileZilla to the computer for further computation and differential gene expression analysis.

### Differential gene expression analysis

All gene names were extracted into column 1 and the respective counts for all samples (four replicates of 0.15uM Serotonin, 10nM Histamine, Control each) tabulated into Microsoft Excel (Version 16.84 (24041420)). 

The averages for all replicates were taken and the fold changes calculated by dividing average of treatments by the respective average of control. The fold changes were then converted to log to the base 2. The P value (<0.05) was then calculated using a paired one-tailed T-test. 
Following this, the calculated P-value was adjusted for false discovery rate (FDR) correction and control using the Benjamini-Hochberg procedure. 

A volcano plot was then made plotting the values of Adjusted P-value (from FDR correction) against log to the base 2 (Log2FC) in  GraphPad prism (Version 10.2.0 (335)).

### Figures

<img width="3459" height="3200" alt="picture 1" src="https://github.com/user-attachments/assets/c8d66568-8d90-4704-8dd8-1e58c2ddb6e7" />

<img width="4217" height="3050" alt="picture 2" src="https://github.com/user-attachments/assets/4132a05b-a53d-47ec-8816-62b9817a35dd" />

## Additional interpretation

| Gene | Treatment | Direction | NCBI annotation | 
|----------|----------|----------|----------|
| LOC118506051   | 0.15 uM Serotonin (5-HT)   | Down, log2FC -2.34   | protein FAN-like | 
| LOC118503537   | 10 nM Histamine   | Up, log2FC +2.4   | uncharacterized   |

Exploratory RNA-seq analysis of _An. stephensi_ exposed to serotonin or histamine identified a distinct top candidate gene for each treatment.
Both candidates are biologically plausible mediators of known effects of malaria-associated histamine and 5-HT in _An. stephensi_. 

Reciprocal BLAST analysis identified the the serotonin-associated gene, LOC118506051, as an orthologue of mammalian FAN (NSMAF), an adaptor linking ingested 5-HT to sphingolipid/ceramide signalling, a pathway implicated in midgut _Plasmodium_ development; and the histamine-associated gene, LOC118503537, as a mosquito-conserved F-box protein with tentative similarity to a putative Rca1/Emi-family APC/C regulators of the cell cycle and meiosis,  a process essential for oogenesis. 

### Limitations

Candidate genes came from exploratory volcano plots. These genes are not yet confirmed as differentially expressed. However, confirming these associations requires count-based re-analysis, RT-qPCR validation, and functional tests by RNAi knockdown measuring ceramide levels, oogenesis, fecundity and Plasmodium infection which were not done within the scope of this project. 


## Requirements

Software:

1. Bash
2. Trimmomatic 0.39
3. HISAT2 2.2.1
4. SAMtools
5. StringTie
6. wget and unzip (for the reference download)

Inputs:

1. Single-end FASTQ files (`.fastq.gz`)
2. Adapter sequence file (`adapters.fa`)
3. Reference genome and annotation (NCBI GCF_013141755.1), downloaded by `Ref_genome_build.txt`


## Important notes

- Raw data are not included.
- Scripts use full paths beginning with `/mnt/ceph/bent4061/RNA_seq/7161/for_project/trimmed`. (May be replaced with your own project folder).
- Run `Adapter_trimming.sh` from the folder containing the raw FASTQ files and `adapters.fa`.
- `Read_mapping.sh` expects trimmed files named `REP*.fastq.gz`.
- The `.txt` files contain SLURM scripts; copy each script into its own `.sh` file before submitting.
- `Transcript_quantification.txt` processes alignment files; abundance estimation is done in StringTie script 03.
- Final abundance files were converted to CSV for differential gene expression analysis, which is not included here.
- A file containing a brief description of the background and approach of this short trial project as well as the entire project log is included

## Relevance and conclusions
10 nM histamine is the blood level seen in severe malaria, and ingesting it made _An. stephensi_ more likely to take a second blood meal. It also increased midgut and salivary-gland infection with _P. yoelii_. 0.15 µM 5-HT is likewise the low, malaria-associated serotonin level, and it increased infection with _P. yoelii_ compared with controls. Both biogenic amines at malaria-associated levels also raised locomotor activity, in ways that depended on temperature and infection. Serotonin and histamine both reach the mosquito in a vertebrate blood meal. These findings suggest the hypothesis that host-derived signals affect mosquito physiology. 

These whole-mosquito effects are well documented, but the genes behind them have not been functionally characterized in mosquitoes. These two genes are therefore candidate molecular links between these blood-meal amines and those phenotypes, providing tentative associated gene linkages and distinct pathways acted on in the mosquito. This is therefore an opportunity for future work in this direction

