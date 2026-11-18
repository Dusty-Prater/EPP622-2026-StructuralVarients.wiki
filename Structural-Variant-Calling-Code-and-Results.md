# Lab Notebook Information
* Dusty Prater
* Server: Isaac 
* Repository URL: https://github.com/Dusty-Prater/EPP622-2026-StructuralVarients/wiki
* Working Directory: `/lustre/isaac24/proj/UTK0505/dprater6/test_3`

<img width="384" height="216" alt="image" src="https://github.com/user-attachments/assets/78f06b2f-e9b5-4548-8141-43ff067f0b34" width="400" align="left" />

The goal of this pipeline is to take PacBio Hifi Reads from the Cherokee Brave cultivar of *Cornus florida* and map them to the whole genome of the Appalachian Spring cultivar of the same species and identify any structural variants in the genome between the two. This species is diploid and has 11 chromosomes. We will then compare the counts of SVs from this analysis to a similar one in lab where we instead mapped only to chromosome 9.  


<br clear="all">



# Set Up 
## Directories and Files

Let's go ahead and make some basic structure to our analysis. We will be adding more structure as we work through the analysis, but the following code will be a good starting place.

```bash
mkdir test_3/
cd test_3/
mkdir analysis/ raw_data/
```
Now, let's get our data into our raw_data/ folder. I want to keep the reference files separate from my raw reads.

```bash
cd raw_data/
mkdir reference_files/ raw_reads/
```
For our long reads, we will be working in the `raw_reads/` folder. After `cd`-ing in there, I made a quick bash script that linked our data from the master folder using `nano link_data.sh`. I made this script in a step wise manner, starting with just the `echo` line. 

```bash
for filename in /lustre/isaac24/proj/UTK0505/module3_data/CherBrave*
do
echo $filename
ln -s $filename .
done
```
And we are going to do something very similar for our reference genome, while working in the `reference_files/` folder. I went ahead and copied over our shell script using `cp ../raw_reads/link_data.sh ./` and edited our file path. 

```bash
for filename in /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/*
do 
echo $filename
ln -s $filename .
done
```
And we can see that this worked by backing up to the `raw_data/` and then running the `tree` command. 

```bash
.
├── raw_reads
│   ├── CherBrave3.fq.gz -> /lustre/isaac24/proj/UTK0505/module3_data/CherBrave3.fq.gz
│   └── link_data.sh
└── reference_files
    ├── AppSpring_1.0.0_Hap1.Chr.fasta -> /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta
    ├── AppSpring_1.0.0_Hap1.Chr.fasta.fai -> /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta.fai
    ├── AppSpring_1.0.0_Hap1.Chr.genes.gff3 -> /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.genes.gff3
    ├── AppSpring_1.0.0_Hap1.Chr.mmi -> /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.mmi
    ├── AppSpring_1.0.0_Hap1.Chr.repeats.gff3 -> /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.repeats.gff3
    └── link_data.sh
```

Now, let's make our `analysis/` folders. We will just be mapping our reads to the reference genome, then looking for structural variants. Normally we would do trimming, but these reads have already been trimmed. 

```bash
mkdir 01_minimap2 02_cutesv
```

## Conda Environments

We will be using the following softwares in our [conda environment](https://github.com/mestato/EPP622_2026/wiki/Long-Read-QC-and-mapping---with-slurm%21#project-set-up). 

```bash
conda create -n svs minimap2 cutesv samtools
conda activate svs
```
# Analysis 

## Minimap2

Okay let's `cd` into our `01_minimap2/` folder and make our script to map our reads to the whole genome. Here is the script I made from `nano minimap2_full_genome.sh`

```bash
#!/bin/bash
#SBATCH --job-name minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=dprater6@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run minimap2 on two sequence sets
for FASTQ in /lustre/isaac24/proj/UTK0505/dprater6/test_3/raw_data/raw_reads/CherBrave3.fq.gz
do

  # The */ matches any text ending with a forward slash.
  SAMPLE="${FASTQ##*/}"
  # second, remove trimmed.fq.gz from the file name
  SAMPLE="${SAMPLE%.trimmed.fq.gz}"

  # minimap2 memory is based on index size; samtools is memory per thread

  minimap2 \
  -a -x map-hifi \
  -t 7 \
  /lustre/isaac24/proj/UTK0505/dprater6/test_3/raw_data/reference_files/AppSpring_1.0.0_Hap1.Chr.fasta \
  $FASTQ \
  | samtools sort -@ 7 -m 6G -O BAM \
  -o $SAMPLE.bam

  samtools index $SAMPLE.bam
  samtools stats $SAMPLE.bam > $SAMPLE.stats.txt
  samtools coverage $SAMPLE.bam > $SAMPLE.coverage.txt
done
```
We can run this script using `sbatch minimap2_full_genome.sh`. Once that runs (it took me about 4 hrs), we get the following files. 

```bash
CherBrave3.fq.gz.bam      CherBrave3.fq.gz.coverage.txt  minimap2_full_genome.sh
CherBrave3.fq.gz.bam.bai  CherBrave3.fq.gz.stats.txt     slurm-6572681.out
``` 


## cuteSV 
Now that we have a bam file of our mapped reads, we can run cuteSV to find our structural variants. Let's `cd 02_cutesv/` and then create a slurm script with `nano cute_sv_full_genome.sh`. Here is what I ran. 

```bash
#!/bin/bash
#SBATCH --job-name cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=4G
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=dprater6@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run cutesv on two sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/dprater6/test_3/analysis/01_minimap2/*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  # We need a working directory, separate for each sample, for cutesv
  mkdir -p ${SAMPLE}_workdir

  cuteSV \
  $BAM \
  /lustre/isaac24/proj/UTK0505/dprater6/test_3/raw_data/reference_files/AppSpring_1.0.0_Hap1.Chr.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8

done
```

Again we can just use the `sbatch` command to run this script. Once that runs, we want to get some stats using SURVIVOR. I ran the following command `SURVIVOR stats CherBrave3.fq.gz.vcf -1 -1 -1 CherBrave3.vcf.stats.txt` on the command line within this folder. When it is complete, we should have the following files.  Note, your slurm output will be named something different but the main things we want here are the vcf file and the stats files. 

```bash
CherBrave3.fq.gz.vcf      CherBrave3.vcf.stats.txt      CherBrave3.vcf.stats.txtsupport  slurm-6575959.out
CherBrave3.fq.gz_workdir  CherBrave3.vcf.stats.txt_CHR  cute_sv_full_genome.sh           slurm-6576056.out
```


## Comparison

Part of this assignment is to compare these results to what we did in lab ([mapping to chromosome 9](https://github.com/mestato/EPP622_2026/wiki/Long-Read-QC-and-mapping---with-slurm%21) and then [running cuteSv and Surivor](https://github.com/mestato/EPP622_2026/wiki/Long-Read-SV-calling-and-JBrowse-viewing)). For this I did some split terminals in VSCode and kept my current dirctory for the exam opened and the other was opened for `/lustre/isaac24/proj/UTK0505/dprater6/module_3`. I then grabbed relevant files for both analysis and made comparison tables.



# Results 

## File Paths for Stats Files

Stats from bam file: `/lustre/isaac24/proj/UTK0505/dprater6/test_3/analysis/01_minimap2/CherBrave3.fq.gz.stats.txt`
Stats from vcf file: `/lustre/isaac24/proj/UTK0505/dprater6/test_3/analysis/02_cutesv/CherBrave3.vcf.stats.txt`

## Table of Output Comparisons

This table came from the output of the `SURVIVOR` commands. 

### Total SV Counts by Mapping Type
| **Mapping** | **Total** | **Deletions** | **Duplications** | **Insertions** | **Inversions** | **Translocations** |
|---|---|---|---|---|---|---|
| Chromosome 9 Mapping| 30,095 | 15,608 | 529 | 13,754 | 204 | 0 |
| Full Genome Mapping | 77,886 | 41,156 | 174 | 33,394 | 334 | 2,828 |

### Total SV Counts for Whole Genome Mapping by Chromosome Location

This table is from the `/lustre/isaac24/proj/UTK0505/dprater6/test_3/analysis/02_cutesv/CherBrave3.vcf.stats.txt_CHR` file. 


Chromosome | Deletions | Duplications | Inversions | Insertions | Translocaitons
-- | -- | -- | -- | -- | --
AppSpring_1.0.0_Hap1_Chr01 | 3,729 | 19 | 23 | 3,158 | 646
AppSpring_1.0.0_Hap1_Chr02 | 3,996 | 7 | 31 | 3,146 | 507
AppSpring_1.0.0_Hap1_Chr03 | 3,403 | 12 | 32 | 2,671 | 307
AppSpring_1.0.0_Hap1_Chr04 | 3,825 | 17 | 47 | 3,140 | 342
AppSpring_1.0.0_Hap1_Chr05 | 3,808 | 10 | 29 | 3,078 | 294
AppSpring_1.0.0_Hap1_Chr06 | 3,714 | 12 | 26 | 3,038 | 238
AppSpring_1.0.0_Hap1_Chr07 | 3,095 | 20 | 33 | 2,381 | 197
AppSpring_1.0.0_Hap1_Chr08 | 3,782 | 24 | 30 | 3,117 | 161
AppSpring_1.0.0_Hap1_Chr09 | 3,349 | 13 | 19 | 2,573 | 84
AppSpring_1.0.0_Hap1_Chr10 | 3,684 | 13 | 29 | 3,028 | 52
AppSpring_1.0.0_Hap1_Chr11 | 4,771 | 27 | 35 | 4,064 | 0


### SV Length for Whole Genome Mapping

This table is from the `/lustre/isaac24/proj/UTK0505/dprater6/test_3/analysis/02_cutesv/CherBrave3.vcf.stats.txt` file. 

Length | Deletions | Duplications | Inversions | Insertions | Translocations | Unknown | 
-- | -- | -- | -- | -- | -- | -- | 
0-50bp | 14,986 | 0 | 0 | 12,933  | 2,828 | 0 | 
50-100bp | 9,232 | 0 | 0 | 8,181 | 0 | 0 |  
100-1000bp | 9,570 | 8 | 103 | 8,405 | 0 | 0 |  
1000-10000bp | 5,589 | 79 | 97 | 3,731 | 0 | 0 |  
10000+bp | 1,779 | 87 | 134 | 144 | 0 | 0 |  

### SV Length for Chromosome 9 Mapping

This table came from `/lustre/isaac24/proj/UTK0505/dprater6/module_3/03_cutesv/CherBrave3.vcf.stats.txt`.

Len | Del | Dup | Inv | INS | TRA | UNK
-- | -- | -- | -- | -- | -- | --
0-50bp | 3,892 | 0 | 3 | 3,836 | 0 | 0
50-100bp  | 3,110 | 0 | 4 | 3,030 | 0 | 0
100-1000bp | 5,529 | 104 | 57 | 4,115 | 0 | 0
1000-10000bp | 2,411 | 338 | 73 | 2,712 | 0 | 0
10000+bp | 666 | 87 | 67 | 61 | 0 | 0

# Final Directory Structure

Using the `tree` command from our working directory: `/lustre/isaac24/proj/UTK0505/dprater6/test_3`. 


```bash
.
├── analysis
│   ├── 01_minimap2
│   │   ├── CherBrave3.fq.gz.bam
│   │   ├── CherBrave3.fq.gz.bam.bai
│   │   ├── CherBrave3.fq.gz.coverage.txt
│   │   ├── CherBrave3.fq.gz.stats.txt
│   │   ├── minimap2_full_genome.sh
│   │   └── slurm-6572681.out
│   └── 02_cutesv
│       ├── CherBrave3.fq.gz.vcf
│       ├── CherBrave3.fq.gz_workdir
│       ├── CherBrave3.vcf.stats.txt
│       ├── CherBrave3.vcf.stats.txt_CHR
│       ├── CherBrave3.vcf.stats.txtsupport
│       ├── cute_sv_full_genome.sh
│       ├── slurm-6575959.out
│       └── slurm-6576056.out
└── raw_data
    ├── raw_reads
    │   ├── CherBrave3.fq.gz -> /lustre/isaac24/proj/UTK0505/module3_data/CherBrave3.fq.gz
    │   └── link_data.sh
    └── reference_files
        ├── AppSpring_1.0.0_Hap1.Chr.fasta -> /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta
        ├── AppSpring_1.0.0_Hap1.Chr.fasta.fai -> /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta.fai
        ├── AppSpring_1.0.0_Hap1.Chr.genes.gff3 -> /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.genes.gff3
        ├── AppSpring_1.0.0_Hap1.Chr.mmi -> /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.mmi
        ├── AppSpring_1.0.0_Hap1.Chr.repeats.gff3 -> /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.repeats.gff3
        └── link_data.sh
```
