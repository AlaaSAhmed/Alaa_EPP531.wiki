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