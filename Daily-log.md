2023-04-29
- cloned git onto upmax. 
- main directories created

Learned how to push to github: 
git add "filename"
git commit -m "message about the commit"
git push

Use: 
git status
To see where you are in the process!

2023-04-31
Moving info about raw data onto uppmax (stand in local computer): 
rsync -P /Users/erikaelisabet/Downloads/SraRunTable.txt erikali@rackham.uppmax.uu.se:/home/erikali/Genome_analysis_VT23/data/meta_data

## Canu assembly preparation 


https://www.uppmax.uu.se/resources/software/installed-software/ - link to uppmax softwhere 
module load canu 
canu help - for information


#!/bin/bash -l
#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 16:00:00
#SBATCH -J canu_job
#SBATCH --mail-type=ALL
#SBATCH --mail-user Erika.Lindberg.3300@student.uu.se

.Load modules
module load bioinfo-tools
module load canu

.Your commands
export outdir = /home/erikali/Genome_analysis_VT23/analyses/01_DNA_ass
canu \
-d outdir \ 
-p ass_L_Ferriphilum \
useGrid=false \
genomeSize=2.41 \ 
-pacbio-raw /home/erikali/Genome_analysis_VT23/data/raw_data/DNA_raw_data/*.fastq.gz




## Quality check (only RNA, do later): 
quality check with fastQC

modules must be loaded each time: 
module load bioinfo-tools <module i want to load>
module avail


Info running fastQC: https://nbisweden.github.io/workshop-ngsintro/2011/lab_qc.html


#!/bin/bash -l
#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 1
#SBATCH -t 00:30:00
#SBATCH -J 01_qual_DNA
#SBATCH --mail-type=ALL
#SBATCH --mail-user Erika.Lindberg.3300@student.uu.se

.Load modules
module load bioinfo-tools
module load FastQC/0.11.8

.Your commands
fastqc -q *.fq

<Command_2...>




Make sure you change all relevant information on the header, such as:
-n Number of cores (do not use more than 2 unless specified in the software
section!). Important! By using this flag you will reserve the number of cores, but you still
need to specify the number of threads (cores) to use on the command of the software to
run (e.g. blastp -num_threads 2). Otherwise you will still be using a single core, even
though you have reserved more.
-t How much time you wish to allocate to this job (dd-hh:mm:ss)
-J A name for your job
--mail-user The system will send messages to this e-mail address specifying when jobs
have started and finished. Useful for monitoring your jobs
NOTE: When the amount of hours you assigned to the job is over, the job will be
cancelled.
Once you have written your script you need to submit it to the cluster using the following
command:
$ sbatch sbatch_script.sh
To see the status of your submitted jobs you can run the following (replace “username” with
your own username):
$ squeue -M snowy -u username
$ jobinfo -M snowy -u username
11


2023-04-11
1. trying: -maxThreads=2 and -corMemory=16000
