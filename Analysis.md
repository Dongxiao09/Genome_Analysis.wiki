# Metadata

![1_metadata_01(1)](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/40479c44-4b46-41ca-be1c-6b04574153d0)
_Table 1: Information about the metadata. All the SRR numbers per tissue, data type, organism and the sequencing technique can be seen._

# De novo Genome Assembly
## Quality Check
The illumina data obtained were quality checked by using the software fastQC. The scaffold 10 was chosen and script is in code page.

![Illumina_Fastqc](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/3b3c1d99-603d-439e-b6da-c94f67c8cb39)

_Figure 1. Per base sequence quality of SRR6058604_scaffold_10.1P_

![Illumina_Fastqc2p](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/b7ccb975-1bf1-4347-aee9-bb6b8ad9ce75)

_Figure 2. Per base sequence quality of SRR6058604_scaffold_10.2P_

As we can see, the quality of illumina data is pretty good so there will be no trimming.

## Genome Assembly
### Canu
Canu is a de novo whole-genome shotgun (WGS) assembler especially designed for long-read sequencing technologies. The pacbio scaffold 10 data SRR6037732 was assembled using Canu. The script is in the code page and was run with the command sbatch. I used two different parameters to run the assembly:
```
canu -p canu_assembly_output_01 -d $OUTPUT maxThreads=4 genomeSize=24.1m -pacbio-raw $INPUT
```
```
#Recommended parameters from github of Canu.
canu -p canu_assembly_output_02 -d $OUTPUT maxThreads=4 genomeSize=24.1m  corOutCoverage=200 "batOptions=-dg 3 -db 3 -dr 1 -ca 500 -cp 50" -pacbio-raw
$INPUT
```

The result of Cana was assembled genome, it generated two files named canu_assembly_output_01.contigs.fasta and canu_assembly_output_02.contigs.fasta. The file canu_assembly_output_01.contigs.fasta will be used in futher analysis because the genome size is much closer to the referenced genome size on NCBI. Script were made and can be seen in the code page.



## Reduction
The goal of redundans is to assist the assembly of heterozygous genomes. The input files was assembled contigs from Canu. It has different functions including Redundancy: remove redundant sequences from the initial assembly; scaffolding: use paired-end sequencing to overlap contig; gap closing: fill the N sequence in the scaffold. For the results of long-read sequencing assembly, we only need to go to the redundancy step. A script was made and can be seen in the code page.

![2_Redundance_01](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/9e872688-1e68-45ee-a974-27cc899e9f58)
_Table 2. Reporting statistics of Redundans._

## Polishing
The error rate of third-generation sequencing is relatively high, and error correction is generally required after assembly to improve accuracy. We used  Pilon in this lab to correct errors in the third-generation genome by introducing next-generation sequencing data. 
There are two input data for Pilon, the genome file in FASTA format and the BAM file that compares the sequencing data to the genome. Among them, BAM files need to be sorted in advance and indexed. For Illumina data, we generally use BWA or Bowtie 2 for sequence alignment. Here I chose BWA and then used samtools to generate the index.A script was made and can be seen in the code page.

## Evaluation
### QUAST
QUAST (Quality Assessment Tool for Genome Assemblies) is a genome quality assessment tool that evaluates genome assembly by calculating various indicators, including basic contig information such as N50, L50, and GC content. It will generate multiple result files, among which the report.html web page has the most comprehensive results, with pictures and data, and report.txt is the main data.A script was made and can be seen in the code page.

![3_quast_01](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/a08e0a69-b4fe-4d7e-b35a-f7723aa17b8e)

_Table 3. Values from QUAST results for both raw assembly genome and polished genome._

N50 statistic defines assembly quality in terms of contiguity. Given a set of contigs, the N50 is defined as the sequence length of the shortest contig at 50% of the total assembly length. It can be thought of as the point of half of the mass of the distribution; the number of bases from all contigs longer than the N50 will be close to the number of bases from all contigs shorter than the N50. N75 is the same meaning with a different proportion 75%.L50: Given a set of contigs, each with its own length, the L50 is defined as count of smallest number of contigs whose length sum makes up half of genome size. L75 is the same meaning with a different proportion 75%.

![Quast_NX](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/970e2ada-ed19-406e-aedd-04ef66addb58)

_Figure 3. the sequence length of the shortest contig of the total assembly length._

### BUSCO
A script was made and can be seen in the code page.

![BUSCO对比_01](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/c2b3c531-6fe3-4527-a5ca-1e6e4ae8388a)

_Table 4. Comparison of BUSCO results with raw assembly and assembly after reduction and polishing._

BUSCO is a software used to evaluate the quality of transcriptome and genome assembly. There are always some conserved sequences among similar species, and BUSCO uses these conserved sequences to compare with the assembled results to identify whether the assembled results contain these sequences.

## RNA Mapping
### Quality Control
The quality of RNA reads was checked using fastQC.A script was made and can be seen in the code page.

![RNA_fastqc](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/270561b9-7909-4933-b286-cd1eabfb2d0f)

_Figure 4. Quality of SRR6040095_scaffold_10.1_

![RNA_fastqc2](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/b7cdd388-7a73-4fb0-a036-bcbe3da0af44)

_Figure 5. Quality of SRR6040095_scaffold_10.2_
We could see from the two graphs, both of them have some bases with quality scores lower than 30. So they will be trimmed using Trimmomatic.

### Trimming
RNA data are trimmed by Trimmomatic. A script was made and can be seen in the code page.
After trimming I use fastQC to do the quality check. Here are results of trimmed data.

![RNA_trimming](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/61ea27a4-ea15-4ea8-a3be-95a51e27a45e)

_Figure 6. Quality of trimmed SRR6040095_scaffold_10.1P_

![RNA_trimming2](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/e290fc42-e8bd-4717-8c0d-512328270769)

_Figure 7. Quality of trimmed SRR6040095_scaffold_10.2P_

From the graghs we could find that base quality was improved by trimming.

## Genome Annotation
### Repeat Masker
RepeatMasker is a program that screens DNA sequences for interspersed repeats and low complexity DNA sequences. Repeatmasker accurately identifies or masks repetitive sequences in the genome through similarity comparison with the reference database, which belongs to the method of homology prediction annotation.

Due to the presence of repetitive sequence structures in the genome, mainly in eukaryotic organisms, repetitive sequences account for a considerable proportion, which will affect the quality of gene prediction and accuracy, and will also cause unnecessary resource consumption. Therefore, before gene annotation, the repetitive sequences in the genome should be detected and masked first. 

There are two types of masking. Hard masking (the default for RepeatMasker) replaces nucleotides with N instead so it is not possible to unmask it without having the original sequence. The type of masking used here was softmasking, which replaces nucleotides with lowercase letters nd it is possible to "unmask" by converting back to uppercase. Since some programs or analysis might be able to use the information about the soft-masked nucleotides, which hard masking destroys. A script was made and can be seen in the code page.A file named pilon_polished.fasta.masked was generated, which contained the masked assembled genome.

### STAR
STAR (Splied Transcripts Alignment to a Reference), an alignment software for aligning trimmed RNA-seq reads to the masked assembled genome. As an alignment tool, we need to generate an index file at first. After alignment bam files were generated containing the reads aligned to the masked assembled genome. A script was made and can be seen in the code page section star.

### BRAKER
BRAKER is a parameter-free, RNAseq-based genome annotation software pipeline. The software integrates GeneMark-ET and AUGUSTUS. The input files are the FASTA sequence of a genome and the bam result file of a transcriptome map. The masked genome obtained from the repeatMasker analysis and all bam files from the STAR were inputs when doing this analysis. A script was made and can be seen in the code page section braker. A file was generated called braker.gff3, which contained the structural annotation of the genome and was important for finding out which positions the upregulated genes were located in the genome.

### EGGNOGMAPPER
The program eggNOGmapper was used to do a functional annotation of the assembled masked genome obtained from the repeatMasker analysis. A script was made and can be seen in the code page. There are two files generated by eggNOGmapper could be used for analyze: functional_annotation.emapper.annotations and functional_annotation.emapper.genepred.gff.

## Differential Expression Analysis
### HTSEQ
HTSeq, as the counting software for read counts, undertakes the comparison results given by the upstream comparison software for clean data, and must be a sort bam file sorted by reads names. So we need to use samtools to sort the bam file before.
Through results from this analysis,we could analyze the expression level of specific genes. The bam-files from the program STAR was used as input as well as a gff3 file from BRAKER. A script was made and can be seen in the code page. Files containing the read counts were generated from this step and used in the DESeq2 analysis.

### DESEQ2
DESeq2 is an R language package designed for normalization, visualization and differential expression analysis of high-dimensional quantitative data. It estimates prior values ​​for log fold change (log2foldchange) and dispersion by empirical Bayes techniques and computes posterior values ​​for these statistics. The expression analyses were visualized with one heatmap and one PCA plot. The R script can be seen in the code page.

DESeq2 provides two data standardization methods: VST (variance stabilizing transformations) and rlog (regularized logarithm), when large samples (such as 100 samples) VST operation is faster. The difference between the results of these two algorithms is essentially that the estimated value of n0 in the y=log2(n+n0) formula is different. Here I tied both two methods to see if there is any difference.

![vst-final](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/3e6cd163-065c-43aa-8a6e-6730e752f50c)

_Figure 8. PCA plot showing how different samples are. standardization method is VST. MSK_ARIL corresponds to aril from the musang king cultivar and MT_ARIL corresponds to aril from the monthong cultivar._

![PCA](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/62db0fb6-b797-43d9-91b9-1556c9f5e4c8)

_Figure 9. PCA plot showing how different samples are. standardization method is rlog. MSK_ARIL corresponds to aril from the musang king cultivar and MT_ARIL corresponds to aril from the monthong cultivar._

In both figures we can can see that the samples from leaf, root and stem are pretty similar and have low variance. This indicates that gene expressions are similar in these tissues. What's more, the four dots correspond to two aril from monthong and two aril from the musang king are close to each other, which means expression for those tissues are quite similar. There is also one dot corresponding to aril from monthong that is far away from all the other dots, which propably means that this sample has a high variance compared to the other samples. 

![Dispersion plot](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/da31c6aa-e7ad-4594-ae68-3066516d69c0)

_Figure 10. Disepersion plot: DESeq2 estimates the dispersion of each gene based on its expression level (average count of replicates within a group) and variance._

![VST_Rlog](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/f8d8b142-6713-4e43-920c-95cf701caea3)

_Figure 11. Compare the results with different normalized data._

The standard deviation of the data after VST normalization is relatively stable; although the VST method seems to work best, the vertical axis in the figure is the square root of the variance (standard deviation), and it is necessary to pay attention to the real variance that may be caused by the experimental treatment. I used vst result for further analysis.

![vst-map-final](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/78f25a94-9bf0-4860-9707-657a5c6ddfcf)

_Figure 12: Heatmap showing the 10 most varied genes across the samples from vst._

We can see a heatmap of the 10 genes with the highest variance in expression level. The gene g948.t1.exon7 has a dark red colour for sample SRR6040092, which corresponds to the tissue leaf. Another gene that has a dark red colour is g2090.t1.exon3 for the sample SRR6156066, which blongs to aril from the monthong cultivar. The gene g942.t1.exon2 is the only red part both appears in two aril from tge musang king cultivar.

When searching on these genes in the augustus.hints.gff3 from BRAKER, the positions of these were obtained. Thereafter, the file functional_annotation.emapper.gff from eggNOGmapper was used to find the ID of these genes by searching on the positions and see if a result showed up. However, when searching on these genes in the functional_annotation.emapper.gff3 file, nothing showed up. 

So I checked all the top 10 genes in figure 11, and I found gene g1016.t1.exon1 has an ID EOY24850, which correspond to function as a WRKY transcript factor. I think this gene is related to the ripening of the fruit, since Tean Teh, Lim, Han Yong et al. mention it in the article The draft genome of tropical fruit durian (Durio zibethinus). What's more, it may also related to the odor and taste of the fruit.

![res](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/8b14cb2a-fa99-4eb4-b24a-4a546d992c0b)

_Figure 13. Summary of resulsts from DESeq2_

![res0-downpng](https://github.com/Dongxiao09/Genome_Analysis/assets/129280496/5334b0d7-5c44-4600-9cbc-e01077b0d404)

_Figure 14. total regulation result from DESeq2_

Due to the results are not very idealistic, I did some extra anaylysis. I extracted the total differential analysis data as the results of two-by-two comparisons, and compared the statistical results of the gene down-regulation in the three groups of Musang King and common durian, monthong and non fruit issues, Musang King and non fruit issues. Then I found even though most of genes still have no record of function, there is a genen g2280.t1.exon1, which has ID EOY21905 and Molecular Function as a (NAC) domain-containing protein. And another one genen g272.t1.exon1 which is 
fgenesh2_kg.2__754__ATCG00860.1 has essential function which is probably not related to photosynthesis, however the function is unclear.

NAC (NAM, ATAF1/2 and CUC2) domain proteins are plant-specific transcriptional factors known to play diverse roles in various plant developmental processes. The NAC domain-containing protein is a downstream component of the ER stress- and osmotic stress-induced NRP-mediated cell-death signaling pathway. So I think genen g2280.t1.exon1 maybe related to fruit life cycle. 






