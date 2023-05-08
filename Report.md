# Novel genome assembly
Leptospirillum ferriphilum is a mineral oxidizing prokaryote that can be used for biomining. It has a genomsize at approximatley ... and for this project the rawdata of the organism is longreads created by Pacbio. 

## Assembly
The first step of reatching the goal of assemblying the prokyotes genom and investigating its expresionlevels is to assemble the longreads into contigs. This step was done with Canu.

The script can be seen here *linkkkk* with canu parameters such as genomesize = 2.6m to match with the approximate size of the L.ferriphilum, -raw and -bacbio indicating we have raw reads gained from pacbio sequencing to work with.


## Assemble quality 
After the assembly of the contigs longreads the quality of the the assembly was done both by Quast and mummerplot. 
### Quast 
The assembly was done into one big (2 565 990) contig and multiple more smaller ones, assumed to be noise. This is a indication of a reasonable assembly since the contig length is quite similar to what is expected for a bacteria of this sort. 

### Mummer
By using mummer and mummerplot for visualisation a comparison of a reference allignment and the newly generated alignment is done (fig 1). 

mummer -mum -b -c $REFERENCE $INPUT > $OUTPUT/mumer_file.mums

###Mummerplot

mummerplot \
-Q $INPUT \
-R $REFERENCE \
$OUTPUT/mumer_file.mums \
-p mumer_file --png

gnuplot mumer_file.gp


![](https://raw.githubusercontent.com/erikaelisabet/Genome_analysis_VT23/main/mumer_file.png)

## Annotation
### Prokka


# Expession level 
The RNA rawdata was obtained by paired end illumina sequencing with the Illumina TruSeq Stranded total RNA kit as library. (KÄLLA, paper)
 Library preparation was performed with
the Illumina TruSeq Stranded total RNA kit. Paired-end sequencing was performed on one HiSeq2500
lane for a total of five L. ferriphilumT samples, three from continuous cultures and two successful extracts
from batch cultures with chalcopyrite. 

### Trimmomatic run
Trimming of only untrimmed experiment ERR2036629


### fastqc result
Parts of the fastqc resluts of ERR2036629 shown below for untrimmed reads, trimmed by trimmomatic and trimmed previously by the autour of the article (to me raw data). We can see that the trimming has been done with trimmomatic sense there is shorter sequences where the adapters has been removed. The trimmomatic trimmed read has similar results to the trimmed sequences we got as raw data which implies that the reads has bee successfully trimmed.  

### fastqc, untrimmed
>>Basic Statistics      pass
#Measure        Value
Filename        ERR2036629_1.fastq.gz
File type       Conventional base calls
Encoding        Sanger / Illumina 1.9
Total Sequences 24278349
Sequences flagged as poor quality       0
Sequence length 126
%GC     56

### fastqc, trimmed by trimmomatic
>>Basic Statistics      pass
#Measure        Value
Filename        trimmed_ERR2036629_1P.fastq.gz
File type       Conventional base calls
Encoding        Sanger / Illumina 1.9
Total Sequences 23753107
Sequences flagged as poor quality       0
Sequence length 36-126
%GC     56

 
### fastqc, trimmed_raw
>>Basic Statistics      pass
Filename        ERR2036629_P1.trim.fastq.gz
File type       Conventional base calls
Encoding        Sanger / Illumina 1.9
Total Sequences 21793091
Sequences flagged as poor quality       0
Sequence length 40-126
%GC     56
>>END_MODULE



## Mapping
### BWA
With BWA, using a reference genome and the paired end pre-trimmed RNA sequences.   

## read counts and visualisation
From the mapped bam files obtaiend from he BWA tool the reads was counted with HTseq. Each experiment expressionparts was counted and label in accordance with the annotated genome gained from prokka.The input gff file gontaining the sequences was prior to the analysis manualy pruned of the longer nucleotide se With the typequnce at the end of the file. In HTseq the type was set to CDS in accordance to the third column in our gff file, and -s reverse due to our input data format origining from paied end illumna sequencing. ?????? 

Choice of  rverse look it up...... https://chipster.csc.fi/manual/library-type-summary.html

After the reads hade been counted and labeled the output of all the experiments where put into a dataframe including the condition each sample was taken from (chopopyrite of under continious conditions). DESeq then was applied for visualisation, estimating the variance-mean
dependence as well as look at possible differential expressions of the samples taken from the differing conditions in their living-environments. 

## Synteny comparison
### balstn

makeblastdb -in $REFERENCE -dbtype nucl -out DB_with_ref

# Your commands
# Run blast
blastn -db DB_with_ref \
-query $INPUT \
-outfmt 6 \
-out $OUTPUT/nblast_out.txt \
-num_threads 4 \

## ACT- Artemis comparison tool

![](https://raw.githubusercontent.com/erikaelisabet/Genome_analysis_VT23/main/act.png)

