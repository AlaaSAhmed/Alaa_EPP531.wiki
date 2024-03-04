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

Test Longqc

```
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version
Run LongQC
```
apptainer exec -B $PWD -B /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/ /sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 4 -o longqc_out/ m84109_240206_204137_s2.hifi_reads.bc2017.bam




Check whether the md5sum numbers are matching- 

```
md5sum m84109_240206_204137_s2.hifi_reads.bc2017.bam.pbi
cat gbru.m84109_240206_204137_s2.hifi_reads.bc2017.bam.md5
```