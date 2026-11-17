# Lab Notebook Information
* Dusty Prater
* Server: Isaac 
* Repository URL: https://github.com/Dusty-Prater/EPP622-2026-StructuralVarients/wiki
* Working Directory: /lustre/isaac24/proj/UTK0505/dprater6/test_3

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/78f06b2f-e9b5-4548-8141-43ff067f0b34" width="400" align="left" />

When I first read this question, I immediately thought of *Dryopteris "semicristata"*. In North America, the fern genus *Dryopteris* forms a hybrid complex (often dubbed "Dryopteris Hell"). The image on the left shows some of the complex with a focus on *Dryopteris "semicristata"*. This is a presumed extinct diploid parental lineage for the tetraploids *D. carthusiana* and *D. cristata* (fun fact, all *Dryopteris* species in North America with a `C*` specific epithet  are polyploids, with *clintoniana* being a hexaploid and the rest being tetraploid). I could imagine a scenario where someone wants to study either *D. carthusiana* and *D. cristata* and using a genome from the surviving diploid parental linage to map against (since big, tetraploid genomes are an issue to work with). The formation of hybrid complexes is relatively common in ferns of temperate regions (although more people are now looking at hybrid complexes in the tropics), with at least 13 other complexes across fern and lycophyte lineages. 

I could also imagine a similar, but more generalized, scenario if you have the reference genome for one species but from one biological sex of the species (e.g. you have long reads from a black bear male but your reference genome was made on a female black bear genome). 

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

We will be using the following softwares in our conda environment. 

```bash
conda create -n svs minimap2 cutesv samtools
conda activate svs
```
# Analysis 

## Minimap2

Here is the script I made from `nano minimap2_full_genome.sh`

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

Once that runs (it took me about 4 hrs), we get the following files. 

```bash
CherBrave3.fq.gz.bam      CherBrave3.fq.gz.coverage.txt  minimap2_full_genome.sh
CherBrave3.fq.gz.bam.bai  CherBrave3.fq.gz.stats.txt     slurm-6572681.out
``` 


## cuteSV 
Now that we have a bam file of our mapped reads, we can run cuteSV to find our structural variants. Let's create a slurm script with `nano cute_sv_full_genome.sh`. Here is what I ran. 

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

Now we want to get some stats using SURVIVOR. I ran the following command `SURVIVOR stats CherBrave3.fq.gz.vcf -1 -1 -1 CherBrave3.vcf.stats.txt`. 

# Results 

## File Paths for Stats Files

Stats from bam file: `/lustre/isaac24/proj/UTK0505/dprater6/test_3/analysis/01_minimap2/CherBrave3.fq.gz.stats.txt`
Stats from vcf file: `/lustre/isaac24/proj/UTK0505/dprater6/test_3/analysis/02_cutesv/CherBrave3.vcf.stats.txt`

## Table of Output Comparisons

| Analysis | Total | DEL | DUP | INS | INV | TRA |
|---|---|---|---|---|---|---|
| Chromosome 9 Only | 30,095 | 15,608 | 529 | 13,754 | 204 | 0 |
| Full Genome | 77,886 | 41,156 | 174 | 33,394 | 334 | 2,828 |
