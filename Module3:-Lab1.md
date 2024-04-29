# Genome Annotation

in the directory `Lab_9` create the Mapping directory-

```
mkdir Mapping
cd Mapping
```




## 5. Download RNA-seq data
in the txt file `accession_list`, paste these accession numbers

```
SRR957672
SRR1909127
SRR1909126
```
Then, download the data from NCBI-

```
spack load sratoolkit

for i in $(cat accession_list.txt);
do
    prefetch $i && fasterq-dump $i
done
```
Merge the two single-end fastq files and compress the output fastq file-

```
cat SRR1909126.fastq SRR1909127.fastq > Redbud_rnaseq_single.fastq
gzip Redbud_rnaseq_single.fastq
```

## 6. STAR index the masked genome

First, soft link the masked genome (from Jackson, who ran the Repeat Masker part)-
```
ln -s /pickett_sphinx/projects/EPP531_AGA/turner/M3Lab1/RepeatMasker/Redbud_Genome_Hap2.fasta.masked
```
Then, index the masked genome-
```
spack load star
STAR \
        --runMode genomeGenerate \
        --genomeDir Hap1 \
        --genomeFastaFiles Redbud_Genome_Hap2.fasta.masked \
        --runThreadN 3
```
## 7. STAR Mapping the RNA-seq Data

```
STAR \
        --genomeDir Hap1 \
        --readFilesIn Redbud_rnaseq_single.fastq.gz \
        --readFilesCommand zcat \
        --outFileNamePrefix Redbud_Hap1-rna_ \
        --outSAMtype BAM SortedByCoordinate \
        --outSAMstrandField intronMotif \
        --limitBAMsortRAM 107374182400 \
        --runThreadN 10 \
>& star_hap1.out
```

Move all results to a new directory

```
mkdir Results
mv Redbud_Hap1-rna_* Results/
```

## 8. BRAKER
Note: this part is ran by our teammate, Jackson. 

first, make the BRAKER directory and copy the input files into it-
```
mkdir BRAKER
cd BRAKER/

cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Ragtag_Salsa_Hap2.masked.fasta .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Viridiplantae.fa .
```
Set the path for BRAKER and AUGUSTUS config files-
```
export BRAKER_SIF=/sphinx_local/images/braker3_latest.sif
export AUGUSTUS_CONFIG_PATH=~/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH
```
Set path for AUGUSTUS config file in singularity interactive shell
```
singularity shell -B $PWD $BRAKER_SIF
export AUGUSTUS_CONFIG_PATH=~/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH

#Exit the interactive shell
Ctrl + D
```

Create a new directory-

```
mkdir braker_hap1
```

Then, run BRAKER
```
singularity exec -B $PWD /sphinx_local/images/braker3_latest.sif braker.pl --genome=Redbud_Ragtag_Salsa_Hap2.masked.fasta \
--bam=Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam \
--prot_seq=Viridiplantae.fa \
--workingdir=braker_hap1 \
--threads 5 \
--useexisting \
--gff3 \
--AUGUSTUS_CONFIG_PATH $AUGUSTUS_CONFIG_PATH \
--species=Ccanadensis
```

Check the gff3 file status

```
cat braker.gff3 | awk '{a[$3]++}END{for(k in a){print k,a[k]}}'
```

Run BUSCO-
```
```
## 9. EnTAP

Copy and rename the BRAKER protein file (I copied it from Jackson;s directory)
```
cp /pickett_sphinx/projects/EPP531_AGA/turner/M3Lab1/Braker/braker_hap1/braker.aa Ccanadensis_protein_hap1.fasta
```
Load the required dependencies
```
spack load diamond@2.0.15%gcc@8.4.1
spack load rsem
spack load interproscan
spack load transdecoder
```
Run EnTAP-
```
/sphinx_local/software/EnTAP-1.0.0/bin/EnTAP \
--runP \
-i Ccanadensis_protein_hap1.fasta \
--ini /sphinx_local/software/EnTAP-1.0.0/entap_config_Oct2023.ini \
-d /sphinx_local/software/EnTAP-1.0.0/bin/uniprot_sprot.dmnd \
-t 5
```