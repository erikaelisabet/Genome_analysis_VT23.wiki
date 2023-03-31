### Aim and goal
The project goal is to assemble a whole genome of L. Ferriphilum and annotate its genes. Thereafter the adaptation mechanism of the bacteria is to be investigated.  By looking at expression levels based on environment adaptation and the bacterias way of adaptation and strategies of surviving will be characterized.  The bacteria was set in both a continuous environment, with iron ions, and in a bioleaching condition, with chalcopyrite present. The expression levels in these two different environments are then analyzed and compared to characterize the bacterias mechanisms and functions as a bacteria in acidic and metal rich environments. 
In order to answer the questions of interest and reach the project goal the following steps will be taken. 


### Method
DNA:  
* Read quality control! (FastQC)
* Assemble 6 longreads from PacBio to a whole genome, trimming is included (Canu 11h)
* Check quality of the assembly (Quast and MUMmerplot)
* Annotate genes of the genome (Prokka and  if interest: eggNOGmapper)
* evaluate genome 
* Synteny comparison with a closely related genome. (Blastn)

RNA: 
* Read quality control, before trim! (FastQC)
* Trim RNA sequences (Trimmomatic) 
* Read quality control, after trim! (FastQC)
* Compare with data given already trimmed 
* align RNA (BWA 5h) from both environment and count reads mapped to CDSs of 3 acidophiles, including the genome of L. Ferriphilum that will have been assembeled in the DNA steps (see above). 
* Check number of reads annotated to which gene (htseq 8h) → checking differential expression levels. Paper : count reads mapped to CDSs of  3 other acidophiles. 

### Time plan
Possible bottlenecks of the project is the Longread assembly done with Canu software taking 11h. This step apart from taking multiple hours it self must be carefully set up and tested so that all pre analysis steps are made correctly. The long analysis must not have to be made again due to faulty results. Hence a lot of time must be spent on making sure  the input and parameters are correctly set. 
Also the Alignment of RNA with BWA and counting of reads annotated to each gene with htseq are time consuming steps that must be carefully set up. 

The following table (Tabel 1) shows the hard deadlines of the project as well as internal deadlines set up to minimize the risk of lack of time towards the end. 

||v12|v13|v14|v15|v16|v17|v18|v19|v20|v21|
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|Internal deadlines||||Genome assembly and Quality check|Annotate genome|Trimmed RNA and Quality check|align and map RNA|All analysis done|||
|Deadlines||Project Plan||Lab checkup|||Lab checkup||Hand in|Presentation|

_Tabel 1, Timetable of project deadlines and internal deadlines._

### Data Management
The data, raw as well as generated, will be organized in three main folders presented below. 

Data - With subfolders: raw_data, preprocessed_data,  meta_data

Code - One script file per area of the analysis. Names such as 01_trimming.py, 02_assembly.py 

Analyses - with subfolders: 01_DNA_preprocessing, 02_DNA_genome assembly, 03_DNA_gene_annotation, 04_RNA_preprocessing, 05_RNA_aligning 
