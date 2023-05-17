# Aim of the project
The purpose of this project is to become familiar with commonly used bioinformatics tools and methods when analyzing sequencing data by reanalyzing data from scientific articles. We will reanalyze the data and interpret the results in a similar way to the authors' original study.

The selected article is titled "The draft genome of tropical fruit durian (Durio zibethinus)", published on October 9, 2017. This paper discusses durian-associated gene studies, report a draft whole-genome assembly of the D. zibethinus Musang King cultivar to provide insights into the evolution and regulation of durian fruit-associated processes through genomic and transcriptomic analysis.

# Methods
To fulfill the project, two different analyses will be performed. The first one is a de novo genome assembly and annotation, which makes use of genomic data from long-read whole-genome sequencing using PacBio. The second analysis is a differential expression analysis, which makes use of paired reads from RNAseq data from Musang King fruit arils and a combined non-fruit group comprising stem, leaf and root profiles.
## 1.Genome assembly
|               | Analysis | Software | Expected running time |
| ------------- | ------------- | ------------- | ------------- |
| 1 |Genome assembly|CANU|~ 11.5h (2 cores)|
| 2 |Removing redundance|Redundans| |
| 3 |Polishing|Pilon| |
| 4 |Assembly evaluation|Quast|< 15min (1 core)|
| 5 |Repeat masking|RepeatMasker| |
| 6 |Annotation|STAR, Braker| |

_Table 1: Analysis of PacBio long DNA raw reads_

## 2. Differential expression analysis
|               | Analysis | Software | Expected running time |
| ------------- | ------------- | ------------- | ------------- |
| 1 |Reads quality check|Fast QC|~15 min (UPPMAX)|
| 2 |Reads preprocessing|Trimmomatic|~ 15min per file (2 cores)|
| 3 |Reads quality check|Fast QC|~15 min (UPPMAX)|
| 4 |Mapping and aligning to assembly|BWA, SAMtools|~ 5h (2 cores)|
| 5 |Counting |HTSeq|~ 8h|
| 6 |Differential Expression Analysis|DESeq2 (R library)| |

_Table 2: Analysis of Illumina transcriptome raw reads_

## 3.Extra Analysis
Additional analysis might be conducted if time allows for it. I will add it here if there is any additional analysis.

# Workflow
In Fig. 1 we can see the workflow for both analyses. The genome assembled from Analysis 1 will be used for mapping the reads from Analysis 2.
![image](https://user-images.githubusercontent.com/129280496/228601381-2b49f21f-d8de-471b-ba01-eb6cfaf2cd0c.png)

_Fig. 1: Input/output workflow diagram_

The blue box represents one software conducting multiple steps. The text outside of boxes represents the data used for the analyses and its format. 

*Since the Pacbio reads don't need to be trimmed, we will skip trimming process.

# Data management
The original raw data and large files generated from analysing will be kept in the UPPMAX project folder. The small outputs, codes, log files and so on will be kept in this GitHub repository. 

![image](https://user-images.githubusercontent.com/129280496/228608609-147bccf7-f2b5-455a-a3a4-eadb991ce58f.png)

_Fig 2: Data structure of the repository. The ellipses indicate that not all directories or files are included in the structure._

# Time Plan
The initial plan is shown in Table 4. Depending on the length of time and results of the analysis, later changes are possible.
|  Week     | Analysis | Deadlines |
| ------------- | ------------- | ------------- | 
| 27/03-02/04 |Read and understand article, project plan| |
| 10/04-16/04|Genome assembly,Redundance,Polishing| assembly|
| 17/04-23/04|Annotation,Evaluation| |
| 24/04-30/04|RNAseq pre-processing, Mapping| |
| 01/05-07/05|Read counting| |
| 08/05-14/05 | differential expression analysis | |
| 15/05-21/05 | |Oral presentation |