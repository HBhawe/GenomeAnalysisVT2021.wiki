# Welcome to the GenomeAnalysisVT2021 wiki!

# Paper chosen for Study
- The research question posed in the paper was to find the genes determining the growth of Vancomycin-resistant Enteroccus Faecium in human serum.
- E. faecium is a bacterium present in the human gut that can result in opportunistic blood infections in patients with compromised immunities.
- Samples were collected from a hospital in Utrecht, Netherlands in 2000 and were sequenced with Illumina, Nanopore and PacBio technologies.
- Reference: Zhang X, de Maat V, Guzmán Prieto AM, Prajsnar TK, Bayjanov JR, de Been M, Rogers MRC, Bonten MJM, Mesnage S, Willems RJL, van Schaik W. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC Genomics. 2017 Nov 21;18(1):893. doi: 10.1186/s12864-017-4299-9. PMID: 29162049; PMCID: PMC5699109. 

***

# Project Plan

* _What is the aim of your project? What question(s) do you want to answer with your research?_
  * The aim of the project is to reproduce and confirm for myself the results of the paper provided so as to get a better understanding of bioinformatics workflows and real world data and analyses. 
  * With the research, the hope is to answer the question regarding the genes which cause pathogenesis of E.faecium in humans. E.faecium cases bloodstream infections.

* _What type of analyses will you perform in order to answer these questions? And inwhich order? Which softwares will you use? Are there any time bottlenecks? If so,can you identify any analyses that will require longer times?_
  - To fully obtain the results, we need to perform a set of analyses based on logical workflows i.e. Quality checks, Trimming reads, genome assembly, annotation and evaluation.
  - We can use the following softwares: Trimmomatic, Spades, Canu, Quast, MUMmerplot, BCFTools, Prokka, BWA, Htseq and Deseq2.
  - There can be time bottlenecks with a few softwares i.e. Trimmomatic can pose a bottleneck as it takes about 50 min per file, and my paper has 7-8 files. 
  - The Htseq software can act as a bottleneck as well as it takes anywhere between 2-7 hours for paired-end reads. 
***


- To fully obtain the results, we need to perform a set of analyses based on logical workflows i.e. Quality checks, Trimming reads, genome assembly, annotation and evaluation.
- We can use the following softwares: Trimmomatic, Spades, Canu, Quast, MUMmerplot, BCFTools, Prokka, BWA, Htseq and Deseq2.
- There can be time bottlenecks with a few softwares i.e. Trimmomatic can pose a bottleneck as it takes about 50 min per file, and my paper has 7-8 files. 
- The Htseq software can act as a bottleneck as well as it takes anywhere between 2-7 hours for paired-end reads. 


* _What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?_
- The timeframe for the project is roughly a month and a half including processing, evaluation and analysis. The Quality checks, trimming and assembly should be done by the 1st deadline so as to ensure ample time to run any extra analyses and evaluate results. The software stage should be over within a month so as to ensure atleast 15 days for analysis and evalation of data.


* _What types of data will you be handling? How much space do you need in order tostore the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)_
- There will be a lot of sequence data, single and paired end, which are to be organized and run analyses on. Space required will be high due to the big sizes of the genomic files.


* _How will you organize your data? (see “Project Organization”)_
- All metadata needs to kept to ensure the best reproducibility possible, with structured and clear data and in non-proprietary formats. Consistency is key. The names for files should be as informative as possible, and spaces should be avoided.
- Appropriate file trees for the project folders have been provided in the code section of this github repository under the file_tree folder.

# Goals

# Basic Analyses

## Genome Assembly with Pacbio Reads
- Pacbio reads are accurate long reads which are the most widely used new sequencing technologies. It is theoretically possible to sequence an entire bacterial genome in one read, but it is preferred to sequence multiple reads to improve overall accuracy.
- Software used was Canu. It takes in the raw fastq reads, corrects them, trims them and then assembles the relevant genome.
- Correct, trim and assembly with Canu (preprocessing step)
- This counts as the preprocessing step of the data, wherein we have to verify the integrity and accuracy of the data before we proceed with our research problem, in order to get the most accurate results.

## Assembly Evaluation
- Software: Quast.
- Reads in the assembled genome and creates multiple file with detailed statistics about the genome.

![Quast report](https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/Quast.PNG)
- As we can see, the assembled genome has 9 contigs and a %GC content of 37.77%.

## Assembly annotation
- Structural and functional annotation is a necessary component of genome analysis in order to find out the functions of certain genes, and using these to reach necessary conclusions about gene expression.
- Prokka was used to annotate the assembly; it auto-detects the organism as bacteria.
- It predicts tRNA's, mRNA's and tmRNA's and stores the annotation in a custom GFF file. This GFF file contains the gene predictions with a locus tag and the size in base pairs.

## Synteny comparison
- Synteny is defined as the collinearity of genes across closely related genomes i.e. if they are in the same/similar position on the genome.
- For synteny comparison, we have to check the genome against a closely related genome.
- For this analysis, _Enterococcus Durans_ was chosen based on the NCBI Taxonomy Browser. An alternative organism that can be chosen is _Enterococcus Faecalis_.
- To run command-line BLAST, we need to create a database for the sequence that is to be used as a reference. This is done through the "_makeblastdb_" command with the in-file being the assembled genome.
- To check the synteny, an alignment file is needed, which can be obtained using command line BLAST with the correct options (-outfmt 6 to create compatible files)
- ACT (Artemis) software displays the various genes present on the genomes and marks them using a red and blue colour scheme.

![ACT Synteny Comparison](https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/ACT_Durans.png)

- The colour scheme shows us the regions of similarity. The red sections indicate areas where the genomes are oriented similarly i.e. are syntenous, while the blue sections show opposite orientations.
- As we can see, there are more red sections than blue, so we can say that our assembled genome for _Enterococcus Faecium_ is relatively conserved and possesses a moderate degree of synteny.


## RNA-seq alignment against assembly
- Before aligning the RNA-seq reads, the assembled genome needs to be indexed. This is done to ensure that the workflow is more efficient. Instead of going through the whole genomic file, which can be very large in size, an indexed genome creates multiple files which make it easier to access the genomic features. This is done through BWA (software).
- Aligning the RNA-seq reads to the assembled genome through bwa-mem. This creates bam files, which further need to be indexed.
- The indexing of the alignment files has to be done for further steps in the workflow.

## Differential expression analysis
- Differential expression analysis is a method to find up-regulation and down-regulation of genes, through which we can find the phenotypic changes between organisms and how they are expressed.
- Gene counts are needed to check the differential expression; HTSEQ takes us in the input files from the RNA read alignment and uses those to output a file with the counts of genes in the RNA reads.
- These gene counts are important as they help us compare the two test groups: treated (Serum) and untreated (BH).
- The gene count files are used by the R package DESeq2 to create plots and statistics about differentially expressed genes.
- On further analysis, we can see how many genes are up-regulated and down-regulated based on their log Fold change value as well as the p-test statistic.
- The log fold change statistic tells us the characteristic of the gene based on its gene count i.e. if we set the untreated as the reference, a positive value means that it is up-regulated in the treated data.
- The p-test is used to filter out the genes which have significance based on a p-value of either 0.05 or 0.1 based on the research being conducted.

![DESeq filtered result based on p-value < 0.05](https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/Deseq_result.PNG)

- As we can see from the DESeq result, 39% of the genes are up-regulated while 39% of the genes are down-regulated and the remaining genes stay at the same level of expression.
- We can graph these values to give a more easier way to understand the data.

![Plot of DESeq data](https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/Rplot_Deseq.png)

# Extra Analyses

## Genome Assembly with Illumina and Nanopore reads
- Illumina is a short read sequencing technology which is the most widely used sequencing technology used today due to its cost and accuracy.
- Oxford Nanopore is one of the new long read sequencing technologies which has a 5-10% error rate.
- A combination of both kinds of sequencing technologies can give us more accurate bases and in turn, improve the quality of the genome assembly.
- The program _Spades.py_ was used to create the assembly. It automatically reads and corrects errors before assembling the genome.


## Assembly Evaluation (Extra steps)
- MUMmerplot used for extra assembly evaluation.
- It tells us how the genome assembly for PacBio reads compares to a reference genome for E.faecium.

![MUMmerplot](https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/mummer_output.png)

- As we can see, the solid red line covers a large chunk of our reference and query sequences, which means that our assembled genome is largely accurate. The red dots show possible alternate bases than can exist. 
- MUMmerplot can also be used for identifying SNP's between closely related genomes.

### 1. PacBio:
- Assembly evaluation with Quast (alternatively can use MUMmertools with reference genome download)
- Assembly evaluation with MUMmerplot (Output in mummer_output.txt). Downloaded genome with wget ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Enterococcus_faecium/representative/GCF_010120755.1_ASM1012075v1/GCF_010120755.1_ASM1012075v1_genomic.fna.gz. In the file mummer_output.txt
- Assembly annotation with Prokka (Completed). Visualise with Artemis (Java issues on uppmax and locally)
- Created genome index with BWA.
- Bwa mem to map RNA reads. Paired end ERR 1797972.
- Htseq error at line 3227 (Error with GTF file)
- Fixed GFF file error by removing FASTA sequences from line 3227 onwards.
- Tested htseq-count with all 3 sets of paired ends reads in RNA_Seq_BH (worked with -t and -i options). Combined results of all three with awk '{ for(i=2; i<=NF;i++) j+=$i; print j; j=0 }' htseq_result_paired.txt > awk_data.txt, pr -mts' ' file1 file2, paste -d' ' file1 file2 and awk '{print $1, $NF}' htseq_test.txt > htseq_counts.txt
- Used the same pipeline for RNA_Seq_Serum (results pending) -> RNA_map.sh, then paired_index.sh and htseq_paired.sh last
- Blast efaecium contigs for synteny (pending) -> chosen enterococcus faecalis (might be too close for any meaningful result). Check genomes with ACT
- Run DESeq2 with both htseq files.


### 2. Hybrid Assembly (Illumina + Nanopore):
- Quality checking, trimming, matching and assembly with Spades. (Completed)
- Assembly evaluation with quast and MUMmer. (Output for MUMmer in mummer_output.txt)
Quast done


### 3. Assembly improvement: Illumina BWA map to PacBio, and then pilon to improve assembly.

#Discussion
