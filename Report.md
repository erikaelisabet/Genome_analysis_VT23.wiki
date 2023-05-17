# Novel genome assembly
Leptospirillum ferriphilum is a mineral oxidizing prokaryote that can be used for biomining. It has a genomsize at approximatley 2.6Mb and for this project the rawdata of the organism is longreads created by Pacbio. The analysis will be made as a replication study of the study published by S. Christel et al [Paper2 - Multi-omics reveal the lifestyle of the acidophilic, mineral-oxidizing model species Leptospirillum ferriphilumT](https://uppsala.instructure.com/courses/73896/files/4589123/download?wrap=1)

## Assembly
The first step of reatching the goal of assemblying the prokyotes genom and investigating its expresionlevels is to assemble the longreads into contigs. This step was done with Canu.

The script can be seen here [01_ass_DNA.sh](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/code/01_ass_DNA.sh) with canu parameters such as genomesize = 2.6m to match with the approximate size of the L.ferriphilum, -raw and -bacbio indicating we have raw reads gained from pacbio sequencing to work with.

* How many contigs do you expect? How many do you obtain?

One long contig, aka a unitig including all genome data where expected since the long read inputs should be able to cover repetative sequences for example that otherwise could make up for uncertainties on genome order and such. However, the Canu output withheld not only a big contig buttwo more smaller ones. One of there match the what the authors of the paper thought could belong to a putative phage. the third and smallest one might be the outcome of contaminants from within the reads, such as noice and errors from the sequencing step. 


| tigLen     | coverage |
| ----------- | ----------- |
| 49619     | 10.49|
| 2565990  | 22.93  |
| 20477 | 1.00   |

tabel 1. Canu output, contig info, full tabel can be seen here: [LFerriphilum.contigs.layout.tigInfo](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/01_DNA_ass/canu_out/LFerriphilum.contigs.layout.tigInfo)

## Assemble quality 

After the assembly of the contigs longreads the quality of the the assembly was done both by Quast and mummerplot. 
### Quast 
The assembly was done into one big (2 565 990) contig and two more smaller ones, assumed to be noise. This is a indication of a reasonable assembly since the contig length is quite similar to what is expected for a bacteria of this sort. I did one evaluation on all three of my contigs, results here: [report.pdf](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/01_DNA_ass/quast_out/report.pdf). But did a secound quast run with the parameter --min-contig set to exclude contigs smaller than 50000 to only evaluate my big, non-noise, contig. The contig coverers 97.567% of the reference genome, which implies a good and close to complete assembly. The full report with N50 values, GC content etc can be found here [report.pdf](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/01_DNA_ass/quast_out/out_again/report.pdf) .


### Mummer
By using mummer and mummerplot for visualization a comparison of a reference alignment and the newly generated alignment is done (fig 1) to get yet another measure of the alignment quality. 

![](https://raw.githubusercontent.com/erikaelisabet/Genome_analysis_VT23/main/mumer_file.png)
Fig 1, Mummerplot reference to novel assembly.  

The figures straight lines show that the reference and the newly assembled genome is the same in those parts. They have a negative slope only due to one of the sequences are reversed in sequence order.   

* How can they help you evaluate the quality of your assembly? Which measure is the best to Summarize the quality of the assembly. (N50, number of ORFs, completeness, total size, longest contig ...)

The N50 score is the same length as the biggest contig, 2565990bp. Which is good since it is a measure of the shortest contig at 50% of the total assembly length, however this was quite expected since the assembly was anticipated to consist of one big contig. For the large contig there is 0.00 mismatches reported per 100bp which is good. With the smaller contigs not excluded 0.016 mismatches per 100bp where detected.  

* How does your assembly compare with the reference assembly? What can have caused the differences?

The reference length is about the same length as the big contig along with the second biggest one, however the smaller one at about 500 is probably not part of the genome, but noise. although the reference length similarly when included is inicating that it might acctualy be part of the Leptospirillum ferriphilum genome. However the difference in length could also come from structural variations beteen our assembly and the reference. Our bacteria might lack some parts of the genome, for example through delitarious events, that our reference still withhold. also to bare in mind we don't know much about the quality of the reference genome and it might have been assembled in a very different way than ours. The "true" genome sequence is not necessarily the reference genome.  

The GC content of the reference (54.14%) and our assembly (54.10%) is also very similar indicating a trustworty assembly. 


## Annotation
### Prokka
By taking the contigs assembled by Canu and put it through the prokka pipeline the target genome was annotated. Parametrs such as --genus Leptospirillum --species ferriphilum --strain DSM_14647 --gram neg and --usegenus was set and both structural and functional annotations were set based on predictions and identification of encoding elements throughout the genome. The following list sums up the annotation of the genome, the assembly of all three contigs where used in this step.  

* organism: Leptospirillum ferriphilum DSM_14647
* contigs: 3
* bases: 2636086
* CDS: 2651
* CRISPR: 1
* gene: 2706
* rRNA: 6
* tRNA: 48
* tmRNA: 1

# Synteny comparison
### Balstn
The annotated genome is blasted to Leptospirillum ferriphilum YSK chromosome to make a synteny comparison between the two species. -outfmt  is set to 6 to get the output to be in pairwise alignment format and number of threads set to 4. 

## ACT- Artemis comparison tool

![](https://raw.githubusercontent.com/erikaelisabet/Genome_analysis_VT23/main/act.png)
Fig 2. Viualisation of synteny comparison to Leptospirillum ferriphilum YSK chromosome.

Figure 2 show what the synteny are very conserved between the different strains of bacteria. It is reversed due to the comparison is made between sequences of different direction of the genome, the whole genome is hence not inverted. However, part of the genome seem to have shifted position (see left part of figure 2) this could probably be due to it is not set an origin. 


# Expession level 
The RNA rawdata was obtained by paired end illumina sequencing with the Illumina TruSeq Stranded total RNA kit as library. [Paper2 - Multi-omics reveal the lifestyle of the acidophilic, mineral-oxidizing model species Leptospirillum ferriphilumT](https://uppsala.instructure.com/courses/73896/files/4589123/download?wrap=1)
Library preparation was performed with the Illumina TruSeq Stranded total RNA kit. Paired-end sequencing was performed on one HiSeq2500
lane for a total of five L. ferriphilumT samples, three from continuous cultures and two successful extracts
from batch cultures with chalcopyrite. 

### Trimmomatic run
As trimmed RNA read was given in this project. Only one of the experiments (ERR2036629) was trimmed by trimmomatic to save time. The results of the trim of this sample reads is below compared to the pretrimminig of the very same sample given from start to see if the trimmomatic job seem to cut the reads in a proper way. The follwing parameters were set: 

* ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 _To define input form, so that it is clear what adapter to remove_
* LEADING:10     _if the start of the reads are below threshold 10 the bases are removed from the reads_
* TRAILING:10    _if the end of the reads are below threshold 10 the bases are removed from the reads_
* SLIDINGWINDOW:4:15    _if bases inside a widow of size 4:15 drops on average to below a threshold they are cut out_
* MINLEN:36    _If a read falls below length 36 it is dropped_
 
* How many reads have been discarded after trimming?

24 278 349 untrimmed reads where present in the raw data. Post trimming from the autours of the paper (källla) 21 793 091 reads where left. Meaning 2 485 258 reads where excluded for experiment ERR2036629. The trimming made in my analysis did not remove quite as many reads. Only 525 242 of the reads was removed leaving 23 753 107. S. Christel et al. did use both a higher threshold for LEADING and TRAILING at 20 which most likely caused more reads to go beneath the minimum length (in the reference study set to 40) and hence less reads where kept.  

* How can this affect your future analyses and results?

Since some reads are excluded we have to be aware in further steps that the distribution of reads might have been put of a little bit. The removed read can not be assumed to have been removed equally from the parts of the genome and can hence caused an untrue expression distribution in later steps.

### Fastqc result
Parts of the fastqc resluts of ERR2036629 shown below for untrimmed reads, trimmed by trimmomatic and trimmed previously by the autour of the article. We can see that the trimming has been done with trimmomatic sense there is shorter sequences where the adapters has been removed. The trimmomatic trimmed read has similar results to the trimmed sequences we got as raw data which implies that the reads has bee successfully trimmed.  
High consistency of a sequenced base is indicated by greater values of Phred.

### Fastqc, untrimmed

The full report of all samples can be shown here [multiqc_report.html](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/03_RNA_quality/fastqc_untrimmed/multiqc_report.html)

Basic Statistics of sample ERR2036629
* Total Sequences 24278349
* Sequences flagged as poor quality       0
* Sequence length 126
* %GC     56

![](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/03_RNA_quality/fastqc_untrimmed/ERR2036629_1_fastqc/Images/per_base_quality.png)
Fig 2. untrimmed RNA sequences of sample ERR2036629 phred quality score 

![](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/03_RNA_quality/fastqc_untrimmed/ERR2036629_1_fastqc/Images/adapter_content.png)
Fig 3. untrimmed RNA sequences of sample ERR2036629 adaptor content

### Fastqc, trimmed in analysis

The full report of all samples can be shown here [multiqc_report.html](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/03_RNA_quality/fastqc_results_trimmed_by_me/multiqc_report.html)

Basic Statistics of sample ERR2036629
* Total Sequences 23753107
* Sequences flagged as poor quality       0
* Sequence length 36-126
* %GC     56

![](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/03_RNA_quality/fastqc_results_trimmed_by_me/trimmed_ERR2036629_1P_fastqc/Images/per_base_quality.png)
Fig 4. trimmed RNA sequences from this analysis of sample ERR2036629 phred quality score 

![](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/03_RNA_quality/fastqc_results_trimmed_by_me/trimmed_ERR2036629_1P_fastqc/Images/adapter_content.png)
Fig 5. trimmed RNA sequences from this analysis of sample ERR2036629 adapter content

### fastqc, trimmed_article
The full report of all samples can be shown here [multiqc_report.html](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/03_RNA_quality/fastqc_trimmed/multiqc_report.html)

Basic Statistics of sample ERR2036629
* Total Sequences 21793091
* Sequences flagged as poor quality       0
* Sequence length 40-126
* %GC     56


![](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/03_RNA_quality/fastqc_trimmed/ERR2036629_P1.trim_fastqc/Images/per_base_quality.png)
Fig 6. trimmed RNA sequences from S. christel et al of sample ERR2036629 phred quality score. 

![](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/03_RNA_quality/fastqc_trimmed/ERR2036629_P1.trim_fastqc/Images/adapter_content.png)
Fig 7. trimmed RNA sequences from S. christel et al of sample ERR2036629 adapter content

From the three phred score quality measures of the ERR2036629 reads we can say that the trimming made by S. Christel et al resulted in the highest quality reads. A high phred score means high consistency of a sequenced base and is hanece a good indication on the quality of the reads. My own trimming also gave reads with a significant increase in quality compared to the untrimmed reads however i does not remove as much adapter content as the trimming steps made by S. christel et al. Tradeoffs must be considered when putting the settings for the trimming. A too high quality read threshold leads to more sequences being excluded and faulty assumptions on the expression levels can be made due to the previous trimming steps.  


## Mapping
### BWA
With BWA, using the genome assembled and annotated on the first part of the analysis the and the paired end pre-trimmed RNA sequences where mapped. the reference genome was first of all indexed then each experiments RNA was mapped to it and created each a sam file for each experiment sample. With the help of samtools the sam file was converted to bam format before being zipped and exported from snowys local directory to a local one.

* What percentage of your reads map back to your contigs? Why do you think that is?

By running samtools flagsat i can get a number on the number of reads that map back to my contigs. the tsv files containing all the samples map back percent can be found here [04_RNA_mapping](https://github.com/erikaelisabet/Genome_analysis_VT23/tree/main/analyses/04_RNA_mapping). and a compiled version here: [BWA_flagstat_tabel.tsv](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/04_RNA_mapping/BWA_flagstat_tabel.tsv) .
For sample ERR2036629, 99.53% of the reads map back to the contig wich is close to 100% meaning all RNA reads most likely come from our bacteria and are in sufficiently good quality to be recognized.  Similar percentage of mapped sequences can be seen for all samples that grew in continuous cultures. However the chalcopyrite samples have much lower mapping percentage at around 70% in the best cases. This might be due to more contamination in the biomining samples and a trickier sample to get clean reads from. For these samples the reads might not all come from our bacteria and does not all seem to be in as good quality as to be recognized as a read agreeing with our contig. 

* What percentage of reads map to genes? 

In tabel X below the number of reads in total as well as the number of reads mapped to genes of the different samples are presented. 
Even-though fastQC already trimmed the sequences of bad quality reads HTseq also has a quality check built in set as default to a- 10 to remove reads with lower quality than 10. these sequences are removed from the calculations of reads mapped to genes to calculate the percentage of genes mapped to reads drawn from only the reads with a properly good quality. 


|                                          | sample 29   | sample 30   | sample 31    | sample 32    | sample 33   |
|------------------------------------------|-------------|-------------|--------------|--------------|-------------|
| __no_feature                             |     2322866 |     2382059 |      1936980 |      2330820 |     2468977 |
| __ambiguous                              |      199337 |      124417 |      1429242 | 1343827      |      165666 |
| __too_low_aQual                          |    18177833 |    18728383 |       652106 | 732140       |    18799114 |
| __not_aligned                            |       93695 |       90541 |      4621774 | 4360622      |       53140 |
| tot sequences (fastqc)                   |    21793091 |    21987020 |     15822040 |     16166487 |    22349216 |
| tot sequences (too low quality excluded) |     3615258 |     3258637 |     15169934 |     15434347 |     3550102 |
| reads counted to genes                   |     1198697 |      786037 |      8611180 |      8742905 |     1027985 |
| % reads to genes                         | 33,15661012 | 24,12164963 |  56,76478223 |  56,64577193 | 28,95649195 |
| Culture                                  | Continues   | Continues   | Chalcopyrite | Chalcopyrite | Continues   |

Tabel 2. tabel of number of reads mapped to genes. 


* How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?

There is a lot of reads that does not map to genes in all samples and especially for the samples grown in a continuous culture. see table 2. The RNA sequenced, map with a much higher percent to the contig but not to the genes. This might be due to some of the sequences belonging to tRNA and rRNA sequences. We only map and count the reads that map to protein coding regions. 

* What do you interpret from your read coverage differences across the genome?

All genes are not expressed equally which is exactly what we want to investigate later on, the differential expression of the different cultures. Some mechanisms are essential to be expressed at all times while others might only be expressed at specific times or under special circumstances. 


## Read counts and visualisation
From the mapped bam files obtaiend from he BWA tool the reads was counted with HTseq. Each experiment expressions was counted and label in accordance with the annotated genome gained from previous annotationstep (see Prokka). The input gff file containing the sequences was prior to the analysis manually pruned of the longer nucleotide sequences at the end of the file. In HTseq the type was set to CDS in accordance to the third column in our gff file. 


### This is not done. 
* What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

Searching through the [HTseq output](https://github.com/erikaelisabet/Genome_analysis_VT23/tree/main/analyses/05_Read_count) the range of mapped reads seemed to go from 0 mapped reads all the way up to Gene LFT_00419 coding for the Spore protein SP21 which had as many reads as 337046 mapped to it for one of the chalcopyrite samples. However very few genes had over 100 000 reads mapped to them and only a small fraction had zero reads mapped to them. 

After the reads had been counted and labeled the output of all the experiments where put into a data frame including the condition each sample was taken from (chalcopyrite of under continuous conditions). DESeq then was applied for visualisation, estimating the variance-mean
dependence as well as look at possible differential expressions of the samples taken from the differing conditions in their living-environments. 

### Expression results: 

The top 20 most diferentially expressed genes between the two cultures are shown in the heatmap below. Created by pheatmap tool and DESeq. [11_rscript.r](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/code/11_rscript.r)

[heatmap.png](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/heatmap.png)

Fig 8. heatmap of the 20 genes with most differentiating expressions. 

Tabel 3 below show a compilation of output data from the annotation of my novel annotated genome and information on in what genes the expression varies the most from the mapping and read count steps of the analysis. The prokka output and the read count data can be found here: 
[Lferriphilum.faa](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/02_DNA_ann/prokka_out/Lferriphilum.faa)
and here: [results_ordered_by_padj.csv](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/04_RNA_mapping/DESeq_out/results_ordered_by_padj.csv). The genes was found in the prokka files by the grep function in bash. For example: grep LFT_02505 Lferriphilum.faa

| Gene ID   | Protein                                      | Category                       | logFold Change    | padj                 |
|-----------|----------------------------------------------|--------------------------------|-------------------|----------------------|
| LFT_02302 | Adenylylsulfate reductase subunit alpha      | sulfate reduction              | -4.49637603033278 | 1.2338885116595e-84  |
| LFT_01752 | hypothetical protein                         | -                              | -5.07402186110195 | 1.72535297538123e-78 |
| LFT_01790 | hypothetical protein                         | -                              | 5.5344972281133   | 1.442959969618e-62   |
| LFT_01325 | Cbb3-type cytochrome c oxidase subunit CcoN1 | Cytochrome c                   | 4.30399090575486  | 1.14600584144103e-57 |
| LFT_01793 | Cation efflux system protein CusA            | Copper/silver resistance       | 4.86655656845745  | 5.00463859290208e-56 |
| LFT_01240 | Sulfite reductase [ferredoxin]               | sulfate reduction              | -5.25045468735513 | 7.57290136726736e-54 |
| LFT_00333 | Flagellin                                    | Motility                       | 2.66983057115593  | 2.77479482806996e-53 |
| LFT_01755 | hypothetical protein                         | -                              | -5.09230925968639 | 3.96036675908414e-47 |
| LFT_00644 | Cobalt-zinc-cadmium resistance protein CzcA  | Cadmium/cobalt/zinc resistance | 3.47071500267584  | 8.83565671467891e-42 |
| LFT_01795 | hypothetical protein                         | -                              | 3.58648979991053  | 6.01185195417665e-39 |
| LFT_02525 | Flagellar biosynthesis protein FlhF          | Motility                       | 5.03298010010525  | 2.6113955038292e-38  |
| LFT_00642 | Cobalt-zinc-cadmium resistance protein CzcC  | Cadmium/cobalt/zinc resistance | 3.95325350800521  | 1.72907155693892e-32 |
| LFT_00334 | B-type flagellar hook-associated protein 2   | Motility                       | 3.78913465803606  | 2.56637131333031e-32 |
| LFT_01791 | Cation efflux system protein CusB            | Copper/silver resistance       | 3.41533214751361  | 2.45328238032495e-30 |
| LFT_00338 | Trans-aconitate 2-methyltransferase          | na                             | 2.48919176812159  | 1.06286662309689e-29 |
| LFT_00339 | hypothetical protein                         | -                              | 3.38399021065448  | 1.36953141012031e-29 |
| LFT_02533 | hypothetical protein                         | -                              | 2.7614714707503   | 2.1728914200175e-28  |

Table 3. The 20 genes with most differential expressions in the two cultures. 


Table 4 show the genes with the most differntially expressed genes of the two cultures, given by the log2foldChange. The original table can be found here. [resOrdered_l2fc.csv](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/resOrdered_l2fc.csv)

|           | baseMean         | log2FoldChange    | lfcSE             | stat              | pvalue               | padj                 | Protein                                      | Function | 
|-----------|------------------|-------------------|-------------------|-------------------|----------------------|----------------------|----------------------------------------------|----------------------------------|
| LFT_02531 | 45.3986402415718 | 5.54996606694893  | 0.899749394005606 | 6.16834654618768  | 6.90077746998003e-10 | 1.6492161105023e-08  | hypotetical protein                          | - |
| LFT_01790 | 444.16531365702  | 5.5344972281133   | 0.323853297014257 | 17.0895194803888  | 1.7763151041666e-65  | 1.40092051215272e-62 | hypotetical protein                          |- |
| LFT_01240 | 195.010315312971 | -5.25045468735513 | 0.331630458384569 | -15.8322450625646 | 1.86448125579008e-56 | 7.3522710853322e-54  | Sulfite reductase [ferredoxin]               |
| LFT_01755 | 129.29121559956  | -5.09230925968639 | 0.343888527351155 | -14.8080231082745 | 1.30007936285077e-49 | 3.84498471563114e-47 | hypotetical protein                          | - |
| LFT_01752 | 217.721418946278 | -5.07402186110195 | 0.265236554522574 | -19.1301755907484 | 1.41596469050573e-81 | 1.67508622886827e-78 | hypotetical protein                          | - |
| LFT_02537 | 11.5629887564259 | 5.04889817123917  | 1.33006442979461  | 3.79598014813375  | 0.00014706126687486  | 0.00118753227790416  | hypotetical protein                          | - |
| LFT_01791 |   20154682.57.00 | 5.03298010010525  | 0.376991979787025 | 13.3503638537577  | 1.17871770792454e-40 | 2.53531463359043e-38 | Cation efflux system protein CusB            | Metal tolerance |
| LFT_01753 | 48.6229529002629 | -4.94699266662018 | 0.487055903488889 | -10.156929894872  | 3.08642426097784e-24 | 2.2128726671132e-22  | hypotetical protein                          | - |
| LFT_01793 | 420.63418932533  | 4.86655656845745  | 0.301218908831046 | 16.156212062992   | 1.0268031581662e-58  | 4.85883254444248e-56 | Cation efflux system protein CusA            | Metal tolerance |
| LFT_01751 | 60.8632207734162 | -4.70193732825471 | 0.440556665386143 | -10.6727186254997 | 1.36571013034704e-26 | 1.40490007321787e-24 | hypotetical protein                          | - |
| LFT_01792 | 120.175632722699 | 4.50813572651617  | 0.438553441533737 | 10.2795584290709  | 8.71258495761946e-25 | 6.64966968055731e-23 | Cation efflux system protein CusA            | Metal tolerance |
| LFT_02302 | 463.946266927216 | -4.49637603033278 | 0.226073013859709 | -19.8890436039529 | 5.06314530840993e-88 | 1.19794017996979e-84 | Adenylylsulfate reductase subunit alpha      | sulfate reduction  |
| LFT_02187 | 13.7958966223144 | 4.36380274828417  | 1.16927872462385  | 3.73204665097109  | 0.000189930315255602 | 0.00146376262506435  | hypotetical protein                          | - |
| LFT_01325 | 4163.41911346607 | 4.30399090575486  | 0.262422392213205 | 16.4010047673755  | 1.88101081894302e-60 | 1.11261789940479e-57 | Cbb3-type cytochrome c oxidase subunit CcoN1 |  Metal tolerance |
| LFT_02527 | 55.4563900577161 | 4.18053410916961  | 0.578191893930693 | 7.23035752153026  | 4.81724148646815e-13 | 1.72690808439146e-11 | Flagellar biosynthetic protein FlhB          |  motility |
| LFT_02533 | 194.702498736521 | 4.15089106552669  | 0.36418923870199  | 11.3976214133095  | 4.29698979974465e-30 | 5.3508830874715e-28  | hypotetical protein                          | - |
| LFT_01986 | 124.874696857778 | 4.0075326846544   | 0.389572155978323 | 10.2870100523236  | 8.0641622510151e-25  | 6.35993596196724e-23 | hypotetical protein                          | - |
| LFT_01796 | 200.153623375747 | 3.95325350800521  | 0.321272238687171 | 12.304995676438   | 8.51409876211204e-35 | 1.67869647259642e-32 | hypotetical protein                          | - |
| LFT_02189 | 30.6176981096505 | 3.90946343262036  | 0.735040763665564 | 5.3187028881559   | 1.04509636044303e-07 | 1.77891941640878e-06 | Regulatory protein AtoC                      | motility |
| LFT_02188 | 20.7663179782313 | 3.84627241912357  | 0.941943969448542 | 4.08333461848623  | 4.43940265598067e-05 | 0.000426976694473588 | hypotetical protein                          | - |

Table 4. Genes sorted by highest absolue value of log2FoldChange,  


* If your expression results differ from those in the published article, why could it be?

Just like in S. Christel et als article I found many mobility, Copper/silver resistance, Cadmium/cobalt/zinc resistance and sulfate reduction genes are among the ones that vary in expression the most between the two cultures. This indicate mechanisms of surviving in heavy metal condition for the bacteria growing in chalcopyrite rich environment. 


* How do the different samples and replicates cluster together? PCA

![](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/04_RNA_mapping/DESeq_out/PCA.png)

Fig X. PCA plot of the samples differential expressions. 

From this PCA plot we can se that the samples from different cultures can be separated by the PC1, which in fact explains 87% of the difference between them. The clustering implies there is in fact a significant difference in expression for the samples of cultures grown under continues conditions and in chalcopyrite. 


* What effect and implications has the p-value selection in the expression results?

A low p-value tells us that the differences in expression is so palpable that there is no chance that the trend shown is there at random. A trend with a high p-value would not provide a trust worth implication and should hence be disregarded. For my analysis I made sure all top genes showing the highest differential expression had a sufficiently high p-value. None of them lower than 5e-30. 


* What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?

The q-value also accounts fo False Discovery Rate(FDR). [q-value](https://www.statisticshowto.com/q-value/ ) 
The padj- score is the one to look at in our case due to this score accounts for falsely significant genes being found due to the large number of testing that is done. 

* Do you need a normalization step? What would you normalize against? Does DESeq do it?
DESeq normalizes the results in order to account for different depths of coverages as well as RNA composition [Normalization](https://hbctraining.github.io/DGE_workshop/lessons/02_DGE_count_normalization.html). By normalization a gene that has a high expression in both samples does not give a much higher differential expression rate. Instead they are normalized to be comparable.  


* What would you do to increase the statistical power of your expression analysis?

I would use more samples from each culture in order to be sure any differences in expression does in fact come from the varying growing environments. 


![](https://github.com/erikaelisabet/Genome_analysis_VT23/blob/main/analyses/04_RNA_mapping/DESeq_out/reslfc_MA.png)
Fig X reslfc MA plot




| Gene ID   | Protein                                 | Category             | logFold Change    | padj                 |
|-----------|-----------------------------------------|----------------------|-------------------|----------------------|
| LFT_01240 | Sulfite reductase [ferredoxin]          | sulfate reduction    | -5.25045468735513 | 7.57290136726736e-54 |
| LFT_01755 | hypothetical protein                    | -                    | -5.09230925968639 | 3.96036675908414e-47 |
| LFT_01752 | hypothetical protein                    | -                    | -5.07402186110195 | 1.72535297538123e-78 |
| LFT_01753 | hypothetical protein                    | -                    | -4.94699266662018 | 2.27927755272818e-22 |
| LFT_01751 | hypothetical protein                    | -                    | -4.70193732825471 | 1.44705895115467e-24 |
| LFT_02301 | Adenylylsulfate reductase subunit beta  | sulfate reduction    | -4.54364717373377 | 8.10610215088526e-15 |
| LFT_02302 | Adenylylsulfate reductase subunit alpha | sulfate reduction    | -4.49637603033278 | 1.2338885116595e-84  |
| LFT_02504 | hypothetical protein                    | -                    | -3.10759799827307 | 1.74759039509481e-10 |
| LFT_02383 | L-ectoine synthase                      |                      | -3.02114028746938 | 3.34500875008798e-16 |
| LFT_02298 |    hypothetical protein       | -                    | -2.33630730512914 | 0.0244437128513367  |
| LFT_02424 |    Nitrogen regulatory protein P-II 1                |                  | -2.28379190505066 | NA                   |
| LFT_02382 |    Diaminobutyrate--2-oxoglutarate transaminase        |               | -2.24363575698794 | 0.00293968794261652 |
| LFT_01754 |    hypothetical protein       | -                    | -2.2038240539715  | NA                   |
| LFT_00915 | hypothetical protein                    | -                    | -2.14070076429851 | 1.98724828405336e-15 |
| LFT_02384 | Ectoine dioxygenase                     | sulfate reduction    | -2.14022876778665 | 8.32634744506906e-08 |
| LFT_02502 |         hypothetical protein           | -                    | -2.13710056574833 | 0.000941428327454853|
| LFT_02300 | Sulfate adenylyltransferase             | sulfate reduction    | -2.10744733938375 | 4.94108364561795e-24 |
| LFT_02160 | hypothetical protein             | -                    | -2.03305758352517 | 4.62649890213684e-16 |
| LFT_02505 | hypothetical protein        | -                    | -2.01527012687959 | 0.00023238615106762 |



