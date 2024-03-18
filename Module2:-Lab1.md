## Symbolically link the data files 

### 1. Hifi Data
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam.pbi .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/gbru.m84109_240206_204137_s2.hifi_reads.bc2017.bam.md5 .
```

### 2. Hi-C Data
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
```
# Sassafras Genome Assembly Pipeline

## Step 1: QC of Hifi Data

Add this line to my bash script
```
nano ~/.bashrc

# then inside the script write:
export PATH=$PATH:/pickett_shared/software/apptainer_unprivileged/bin/
```
Apply the change:
```
source ~/.bashrc
```

Test Longqc:
```
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version
```

Run LongQC:
```
apptainer exec -B $PWD -B /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/ /sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 4 -o longqc_out/ m84109_240206_204137_s2.hifi_reads.bc2017.bam
```

Import LongQC results to personal device:
```
scp aahmed26@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/alaa/Lab_3/1_Data/longqc_out/web_summary.html .
```
[LongQC Results](https://github.com/AlaaSAhmed/Alaa_EPP531/blob/main/LongQC_results_Alaa.html)

## Step 2: Converting BAM to Fastq

```
spack load bedtools2
bedtools bamtofastq -i m84109_240206_204137_s2.hifi_reads.bc2017.bam -fq sassafras_bedtools_HiFI_reads.fq
```

## Step 3: QC of Hi-C Data

load FastQc
```
spack load fastqc
```

Run FastQC on Hi-C Files

```
mkdir Hi-C_fastqc
fastqc *fastq.gz -o Hi-C_fastqc
```
Import FastQC results to personal device:
```
scp aahmed26@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/alaa/Lab_3/1_Data/Hi-C_fastqc/*.html Desktop/
```
[FastQC R1 Results](https://github.com/AlaaSAhmed/Alaa_EPP531/blob/main/salbidum01_1334141_S3HiC_R1_fastqc_Alaa.html) | [FastQC R2 Results](https://github.com/AlaaSAhmed/Alaa_EPP531/blob/main/salbidum01_1334141_S3HiC_R2_fastqc_Alaa.html)
## Step 4: Downsampling HiFi Reads (from 103x to 80x)

The total number of reads in the 103x coverage is 5450316. Hence, the desired number of reads to downsample my data to 80x coverage is (5450316/103) * 80 = 4233255 reads. So we add this number to the seqtk command as follows-

```
spack load seqtk@1.3%gcc@8.4.1
seqtk sample -s100 sassafras_bedtools_HiFI_reads.fq 4233255 > sassafras_80x-hifi.fq
```

## Step 5: Genome Assembly with Hifi Data:

Create a bash script `hifiasm.sh` with the following command:

*haven't run this*
```
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_no_Hi-C \
-t 3 \
--hg-size 800m \
sassafras_samtools_HiFI_reads.fq
```

## Step 6: Genome Assembly (Hifi + Hi-C Data)
*not executed yet*
```
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C \
-t 3 \
--hg-size 800m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq
```

# Installing Conda

Downloading the Miniconda bash script in the home directory
```
cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.12.0-Linux-x86_64.sh
```

Running the script
```
bash Miniconda3-py39_4.12.0-Linux-x86_64.sh
```

After installing conda, log out and log in again. Then run these commands to use Bioconda-
```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```


# Miscellaneous:

To check whether the md5sum numbers are matching in the bam file, run these commands- 
```
md5sum m84109_240206_204137_s2.hifi_reads.bc2017.bam.pbi
cat gbru.m84109_240206_204137_s2.hifi_reads.bc2017.bam.md5
```