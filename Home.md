# Welcome to the GenomeAnalysisVT2021 wiki!

# Paper chosen for Study
- The research question posed in the paper was to find the genes determining the growth of Vancomycin-resistant Enteroccus Faecium in human serum.
- E. faecium is a bacterium present in the human gut that can result in opportunistic blood infections in patients with compromised immunities.
- Samples were collected from a hospital in Utrecht, Netherlands and were sequenced with Illumina, Nanopore and PacBio technologies.
- Reference: "Zhang X, de Maat V, Guzmán Prieto AM, Prajsnar TK, Bayjanov JR, de Been M, Rogers MRC, Bonten MJM, Mesnage S, Willems RJL, van Schaik W. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC Genomics. 2017 Nov 21;18(1):893. doi: 10.1186/s12864-017-4299-9. PMID: 29162049; PMCID: PMC5699109". 

***

# Project Plan

* _What is the aim of your project? What question(s) do you want to answer with your research?_
  - The aim of the project is to reproduce and confirm for myself the results of the paper provided so as to get a better understanding of bioinformatics workflows and real world data and analyses. 
  - With the research, the hope is to answer the question regarding the genes which cause pathogenesis of E.faecium in humans. E.faecium cases bloodstream infections.

* _What type of analyses will you perform in order to answer these questions? And inwhich order? Which softwares will you use? Are there any time bottlenecks? If so,can you identify any analyses that will require longer times?_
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
  - All slurm files have been saved in a separate metadata folder to provide detailed logs about all the processes used and any warnings that may occur.
  - Every step of the workflow has its own dedicated folder with intermediate files included and labeled in a way that is easy to understand.

***
# Goals

- The main goal of this project is to find out the differential expression of the E. faecium bacterium and to find out which genes are responsible for increased growth in enriched medium.
- It is also very necessary to test the reproducibility of papers in order to further research and get more accurate data as an aspiring bioinformatician.
- To see whether the genes responsible can be used as drug targets to prevent opportunistic infections by E. faecium.
***

# Basic Analyses

## Genome Assembly with Pacbio Reads
- Pacbio reads are accurate long reads which are the one of most widely used 3rd generation sequencing technologies. It is theoretically possible to sequence an entire bacterial genome in one read, but it is preferred to sequence multiple reads to improve overall accuracy.
- Software used was Canu. It takes in the raw fastq reads, corrects them, trims them and then assembles the relevant genome.
- We do this to avoid any discrepancies in our workflow, to test the accuracy and integrity of the sequence data and fix any wrong base-calling that occurs during sequencing. We also use this to remove adapter sequences that are added to the sample when it is being sequenced.
- This counts as the preprocessing step of the data, wherein we have to verify the integrity and accuracy of the data before we proceed with our research problem, in order to get the most accurate results.

## Assembly Evaluation
- Software: Quast.
- Reads in the assembled genome and creates multiple files with detailed statistics about the genome.
- We can use this software to view the quality statistics of the assembly in various formats like html, pdf, txt and tsv.
- It contains various statistical parameters to show the quality of the assembly like N50, N75, %GC, no.of contigs, etc.
- Using these statistics, we can conclude whether the assembly is good or bad and proceed further.

<p align="center">
  <img src="https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/Quast.PNG">
</p>
- As we can see, the assembled genome has 9 contigs and a %GC content of 37.77%.
- Using the above-mentioned statistics, we can say that there are acceptable values for most of the parameters like N50, %GC and #N's per 100kbp, which is a data integrity statistics for uncalled bases.
- We can then proceed with further steps. 

## Assembly annotation
- Structural and functional annotation is a necessary component of genome analysis in order to find out the functions of certain genes, finding structural elements of the genome, and using these to reach necessary conclusions about gene expression.
- Prokka was used to annotate the assembly; it auto-detects the organism as bacteria.
- It predicts tRNA's, mRNA's and tmRNA's and stores the annotation in a custom GFF file. This GFF file contains the gene predictions with a locus tag and the size in base pairs.
- Prokka also stores the output in a multitude of other formats, which can be used by the researcher for a closer look.

<p align="center">
  <img src="https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/GFF_file.PNG">
</p>

## Synteny comparison
- Synteny is defined as the collinearity of genes across closely related genomes i.e. if they are in the same/similar position on the genome.
- For synteny comparison, we have to check the genome against a closely related genome, as the closest comparison we can get phylogenetically is to check a close genome and see how they differ evolutionarily.
- For this analysis, _Enterococcus Durans_ was chosen based on the NCBI Taxonomy Browser. An alternative organism that can be chosen is _Enterococcus Faecalis_.
- To run command-line BLAST, we need to create a database for the sequence that is to be used as a reference. This is done through the "_makeblastdb_" command with the in-file being the assembled genome.
- The query sequence of _Enterococcus Durans_ was downloaded through the NCBI FTP platform.
- To check the synteny, an alignment file is needed, which can be obtained using command line BLAST with the correct options (-outfmt 6 to create compatible files)
- ACT (Artemis) software displays the various genes present on the genomes and marks them using a red and blue colour scheme.

![ACT Synteny Comparison](https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/ACT_Durans.png)

- The colour scheme shows us the regions of similarity. The red sections indicate areas where the genomes are oriented similarly i.e. are syntenous, while the blue sections show opposite orientations.
- As we can see, there are more red sections than blue, so we can say that our assembled genome for _Enterococcus Faecium_ is relatively conserved and possesses a moderate degree of synteny.

## RNA-seq alignment against assembly
- Before aligning the RNA-seq reads, the assembled genome needs to be indexed. This is done to ensure that the workflow is more efficient. Instead of going through the whole genomic file, which can be very large in size, an indexed genome creates multiple files which make it easier to access the genomic features. This is done through BWA (software).
- Aligning the RNA-seq reads to the assembled genome through bwa-mem. 
- The default output of bwa mem is a SAM file, which is a highly inefficient way of storing sequence data, so we need to use the bash piping operator (>) to create a BAM out-file instead as it saves a lot of storage space.
- These bam files then need to be indexed as they are still fairly large, so samtools index is used again to create .bai files which are BAM indexes.
- The indexing of the alignment files has to be done for further steps in the workflow.

## Differential expression analysis
- Differential expression analysis is a method to find up-regulation and down-regulation of genes, through which we can find the phenotypic changes between organisms and how they are expressed.
- Gene counts are needed to check the differential expression; HTSEQ takes us in the input files from the RNA read alignment and uses those to output a file with the counts of genes in the RNA reads. HTSEQ uses the indexed bam files for the RNA read alignment step and creates files that have been piped into .txt files to preserve storage space as well as make it easier to process.
- These gene counts are important as they help us compare the two test groups: untreated (Serum) and treated (BH).
- The gene count files are used by the R package DESeq2 to create plots and statistics about differentially expressed genes.
- On further analysis, we can see how many genes are up-regulated and down-regulated based on their log Fold change value as well as the p-test statistic.
- The log fold change statistic tells us the characteristic of the gene based on its gene count i.e. if we set the untreated as the reference, a positive value means that it is up-regulated in the treated data.
- The p-test is used to filter out the genes which have significance based on a p-value of either 0.05 or 0.1 based on the research being conducted.
- Furthermore, the log2FoldChange statistic  and a statistic called the q-value (False Positive prevention) can be used to filter out significant genes as well.

<p align="center">
  <img src="https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/Deseq_result.PNG">
</p>

- As we can see from the DESeq result, 39% of the genes are up-regulated while 39% of the genes are down-regulated and the remaining genes stay at the same level of expression.
- In the paper, the researchers have chosen values of log2FoldChange > 2 or < 0.5 to test for significance along with q-value<0.001. 
- In my analysis, if I choose values of log2FoldChange > 2.0, I get 362 significantly expressed genes. On further finetuning, we can get closer values as what the researchers have chosen.
- We can graph these values to give a more easier way to understand the data.

![Plot of DESeq data](https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/Rplot_Deseq.png)

- The blue dots in the plot are the genes that are seen as significant based on the p-test. The up- and down-regulated genes are nearly equal as seen in the plot. The grey dots are 'noise' and are those genes which do not pass the p-test statistic for significance.
- There are more steps we can take to modify this plot, where the researcher can click the dot and it provides with that gene name.
- If the TN-seq data was analysed for expression, it would be easier to pinpoint the genes responsible for growth and pathogenesis.
***

# Extra Analyses

## Genome Assembly with Illumina and Nanopore reads
- Illumina is a short read sequencing technology which is the most widely used sequencing technology used today due to its cost and accuracy.
- Oxford Nanopore is one of the new long read sequencing technologies which has a 5-10% error rate.
- A combination of both kinds of sequencing technologies can give us more accurate bases and in turn, improve the quality of the genome assembly.
- The program _Spades.py_ was used to create the assembly. It automatically reads and corrects errors before assembling the genome.
- To double check this assembly, quast was used to perform a quality assessment on the hybrid assembly.

<p align="center">
  <img src="https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/Hybrid_quality.PNG">
</p>

- As per the report, it has a high N50 and the %GC content is the same as the PacBio reads. 
- On further inspection, we can see that the assembly has a high N75 and L75 value. This means that there is 1 read that covers atleast 75% of the assembly and L75 has a value of 3 which further says that there are 3 reads that cover atleast 75% of the bases in the assembly. 

## Assembly Evaluation (Extra steps)
- MUMmerplot used for extra assembly evaluation.
- It tells us how the genome assembly for PacBio reads compares to a reference genome for E.faecium.

<p align="center">
  <img src="https://raw.githubusercontent.com/HBhawe/GenomeAnalysisVT2021/main/images/mummer_output.png">
</p>

- As we can see, the solid red line covers a large chunk of our reference and query sequences, which means that our assembled genome is largely accurate. The red dots show possible alternate bases than can exist. 
- MUMmerplot can also be used for identifying SNP's between closely related genomes.

***

# Software-related Questions
> These questions have been answered depending on the software used.
> Questions may have been removed depending on their relevance to the choice of software used as well as the research conducted.


### DNA Assembly
- What information can you get from the plots and reports given by the assembler (if
you get any)?
  - We can get the quality reports of the data as well as logs for the assembler. Canu also has multiple intermediate files which show the unitigs and a sequence 'store' which includes read lengths and logs etc. 
- What intermediate steps generate informative output about the assembly?
  - Many assemblers have intermediate steps that correct and trim the reads and can provide us with accuracy data for the assembly.
- How many contigs do you expect? How many do you obtain?
  - I expected 9-10 contigs for my genome as it was sequenced in Pacbio and was 3Mb long. Canu gave me 9 contigs for the assembly which is around as expected.
- What is the difference between a ‘contig’ and a ‘unitig’?
  - A contig is a set of reads that includes all the reads and leaves no gaps. Contigs are made up of multiple unitigs. Unitigs on the other hand are a type of contig which contains overlaps and is 'fully consistent' with the data.
- What is the difference between a ‘contig’ and a ‘scaffold’?
  - A scaffold is a set of one or more contigs with distances assigned to gaps between contigs.
- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?
  - A k-mer is a set of k bases in a DNA sequence. It allows us to divide the sequence into multiple k size chunks. Choosing a k-mer varies based on the sensitivity and specificity we need. a k=1 mer is very popular as it is basically a GC analysis. Many tools use k=31 as it can be easily translated into 64 bit systems. 31-mers are specific enough for mammalian and bacterial genomes. Using smaller k-mer sizes gives us more overlap between sequences which may not be efficient. The benefit of using a smaller k-mer is that it is more specific to the sequence. Larger k-mers cause saturation.
- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
  - The read-correction step is performing quality checks on the reads in order to create the most accurate possible assembly. It checks the reads and corrects and trims any possible adapters or wrong bases. It uses the consensus sequence of the reads to correct the errors.
- How different do different assemblers perform for the same data?
  - Different assemblers have different methods of creating assemblies based on read correction and trimming. Canu processes the reads, checks for errors and trims the reads before assembling the reads. Assemblers also have different memory requirements based on the type of data involved.
  - Inspite of these differences, most of the time the results from different assemblers are pretty similar.
- Can you see any other letter apart from AGTC in your assembly? If so, what are
those?
  - I cannot see any other letters except AGTC in my assembly.

### Assembly evaluation
- What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
  - N50 is a type of quality measure such that it is the length of the largest contig which covers atleast 50% of the bases in the assembly. Similarly N90 means 90% coverage. They help us in estimating the quality of the assembly by showing us how many 'large' contigs we have. This tells us how our sequence data is stored and how accurate it can be. The best measure to summarise the quality of the assembly is a combination of multiple measures i.e. N50, longest contig and L50, along with %GC content.
- How does your assembly compare with the reference assembly? What can have caused the differences?
  - My assembly is less accurate than the reference assembly, which is expected. The software used, the settings for the respective software as well as a degree of 'randomness' can contribute to having differing assemblies.
- Why do you think your assembly is better/worse than the public one?
  - My assembly is worse than the public one available because in order to be publicly available, an assembly has to go through various checks to make sure it meets all criteria to publish it. Errors in software used can also create 'worse' assemblies.

### Annotation
- What types of features are detected by the software? Which ones are more reliable
a priori?
  - Features from coding sequences like exons, tRNA's and rRNA's. For the features it identifies, it provides an accession number for the relevant database as well as a tag if it is ab-initio. It also provides a name/function for the predicted protein.
- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
  - There are hundreds of CDS features, including exons and predicted hypothetical proteins. There are only a few predicted tRNA's and rRNA's. The authors of the paper I have chosen have provided accession numbers for the genome wide annotation on NCBI CP014529 – CP014535. On inspecting this data, I can say that the annotation they have obtained is similar to the annotation for my assembly. It contains a lot of ab initio predictions of proteins. According to their annotation, they have approximately 1000 ab initio predictions which is very close to the number my annotation has.
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
  - A large number of genes are tagged as hypothetical proteins. It might be as there may not be an adequate amount of research conducted on this organism and related organisms. We can tackle this problem by conducting genome wide studies of these proteins and trying to find functions for these sequences.
- How can you evaluate the quality of the obtained functional annotation?
  - We can evaluate the quality of the functional annotation by comparing against other genomes of the same species. Another method is to check the reference sequence of this organism from NCBI and visualise the sequences using a software like Artemis.
- How comparable are the results obtained from two different structural annotation
softwares?
  - On trying web based EggNOGMapper, I got errors and it resulted in a blank annotation file.

### Homology Search

- How relevant is the output format that you choose?
  - The output format for BLAST is important as it can change with the next step in the workflow. In my case, I needed a .crunch outfile for my BLAST comparison so I used the -outfmt flag with the parameter value of 6. Depending on the output, we can visualise the BLAST files in different ways that might be easier to read.
- How do the resulting hits vary when you change the minimum e-value?
  - The optimal e-value should be as close to 0 as possible. On changing this minimum e-value, we can get incorrect or inaccurate hits for our query sequence. This can cause accuracy issues down the line depending on the analysis required.
- How is the alignment score calculated?
  - Alignment scoring has its own matrix calculations i.e. PAM and BLOSUM. These methods change how the alignment is scored based on gaps, mismatches and matches. These scoring matrices calculate the value for each base and then display the final value for the whole sequence as the alignment score.
- How important is the number of threads when you blast against a database, or
against a particular sequence?
  - For larger genomes and databases, more threads can be required to get faster results. We can use the num_threads flag to set the amount of CPU threads being used. This is mainly to increase performance of the BLAST search and be more time-efficient.

### Mapping
- What percentage of your reads map back to your contigs? Why do you think that is?
  - BWA does not give advanced statistics like this, but it can give us read statistics. It read in nearly 3Mb of reads according to the log file. 3Mb is almost 95% of my assembled genome. If we use samtools flagstat, I can see that my reads cover ~98% of the assembled genome.
- What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
  - mRNA's are more difficult to map 
- What percentage of reads map to genes?
  - One of my RNA reads covers nearly 75% of my sequence. So only a few reads can map to the genes.
- How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?
  - As we are using long read sequencing (PacBio), there might be discrepancies in read mapping due to the way it works. There might be sections that are missed. Pacbio has a ~15% error rate so there are reads in this data that may be wrong.
- What do you interpret from your read coverage differences across the genome?
  - Read coverage differences may be caused due to the sequencing technologies used or errors in base calling. Assembler algorithms also might cause subtle differences between each read. A bigger cause for this may be the genome size.
- Do you see big differences between replicates?
  - There a couple of technical replicates for both samples from Serum and rich medium. There are small differences between the read coverage of replicates like in the order of 0.01 - 0.1%. I do not know what constitutes as a big difference in this type of data but 0.1% out of a 3Mb genome can be significant.

### Post-mapping analyses
- What is the structure of a SAM file, and how does it relate to a BAM file?
  - A SAM file is a sequence alignment file which contains a header with the query name and various other quality parameters as well as the sequence in question. The relation between SAM and BAM is that they are basically the same, but BAM is the binary version of the SAM i.e. machine readable.

### Read Counting
- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?
  - The distribution of the gene counts is varied across the genome. This is due to the fact that the genes are only expressed at the location at which they have a function. eg. Birds, the genes which govern wing formation are only expressed under certain conditions and depending on the location of the gene. Most genes are expressed in the genome. The higher the count is for a gene, the more reads that show that is expressed. To find the exact value of the gene expression count, we need to make use of multiple parameters like RPM, FPKM and TPM.

### Expression analyses
- If your expression results differ from those in the published article, why could it be?
  - My expression results differ from the article. This can be due to the software used, the flags as well as the type of data used. I have used only the Pacbio reads to create the genome assembly, the authors will have used all the reads (Pacbio, Illumina and Nanopore) and piled them up to create a better assembly. This can lead to slight differences in the consensus assembly and can affect RNA read mapping and feature counting.
- How do the different samples and replicates cluster together?
- What effect and implications has the p-value selection in the expression results?
  - The p-value is an effective test statistic which can help us filter out non-significant expression. Using different p-value thresholds can give us different values of up- and down-regulation.
- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?
  - The q-value in statistics is a value used to test for false positivity in statistical data. It is used as an extension to the p-value as some values accepted using the p-test can still be false positives. We should ideally use the q-value to test whether a result is statistically significant in order to improve accuracy as well.
- Do you need a normalization step? What would you normalize against? Does
DESeq do it?
  - We can use a normalization step in DESeq to increase the statistical power. We usually normalise against the log2FoldChange value as this value tells us how the gene is being expressed. It is optional to use LFC shrinkage using apelgm as a normalisation step. In this case, the result before normalisation is nearly identical to the one after, so we can make the assumption that DESeq has a built-in normalisation step.
- What would you do to increase the statistical power of your expression analysis?
  - In order the increase the statistical power of my analysis, I would increase the number of biological replicates during the RNA reads phase in order to increase accuracy. More replicates would also mean that the RNA mapping would be better overall.
***

# Conclusion & Discussion
- In conclusion, we can see that in this project, I got an equal amount of up-regulated and down-regulated genes (39%) as compared to the 27% in the paper. This proves that it is difficult to produce the exact same results as academic works, due to the amount of factors involved i.e. software used, time constraints, processing power, etc.
- The parameters used to filter the data are also different. I have used just the p-test, but I can use the log2FoldChange parameter to further filter the data to be more statistically powerful which will allow us to be more consistent with the research paper.
- Biologically speaking. we can see that there is differential expression taking place between the Human serum and the BH medium, which further can be used to pinpoint the genes getting up- and down-regulated. The TN-seq data can be used for this purpose so that as researchers we can see the exact genes responsible for excess growth and apply this knowledge to prevent E.faecium from opportunistically attacking immunocompromised patients.
- This research can be very valuable in medical fields and should be encouraged.
- Trying to reproduce the steps as described in the paper has given me valuable experience in how a modern bioinformatics workflow is like.
- I have learned a lot about how modern bioinformatics workflows function and how HPC clusters can be used to efficiently perform all the required processes in the correct manner and with a lot of troubleshooting.
- I personally think that troubleshooting errors is also a skill that must be learned by applying theoretical knowledge to practical applications.
***