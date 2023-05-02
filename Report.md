## Assembly
The assembling of the long reads into contigs where done with the help of Canu. 

### Canu

## Assemble quality 
After the assembly of the contigs longreads the quality of the the assembly was done bot by Quast and mummerplot. 
### Quast 
The assembly was done into one big () and two very small () contigs. The two smaller is assumed to be noise. 
### Mummerplot


## Annotation
### Prokka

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
