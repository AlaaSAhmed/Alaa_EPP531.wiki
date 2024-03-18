## 1. Troubleshooting the Hifiasm assembly with (-s) and (--hg-size) parameters

Here, I used -s value of 0.4, and hg-size 1700 megabase.

```
/sphinx_local/software/hifiasm/hifiasm \
-o 103x_Sassafras_V1.0_with_Hi-C_0.4 \
-t 10 \
-s 0.4 \
--hg-size 1700m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq \
>& hifiasm_output.txt
```

## 2. Convert Hifiasm output to FASTA file

```
# hap1
awk '/^S/{print ">"$2;print $3}' 103x_Sassafras_V1.0_with_Hi-C_0.4.hic.hap1.p_ctg.gfa > 103x_Sassafras_V1.0_with_Hi-C_0.4.hic.hap1.p_ctg.fasta

# hap2
awk '/^S/{print ">"$2;print $3}' 103x_Sassafras_V1.0_with_Hi-C_0.4.hic.hap2.p_ctg.gfa > 103x_Sassafras_V1.0_with_Hi-C_0.4.hic.hap2.p_ctg.fasta
```

## 3. Generate stats for the Hifiasm assembly

```
/sphinx_local/software/bbmap/stats.sh -Xmx10g in=103x_Sassafras_V1.0_with_Hi-C_0.4.hic.hap1.p_ctg.fasta > 103x_Sassafras_V1.0_with_Hi-C_0.4.hic.hap1.p_ctg.stats.txt

/sphinx_local/software/bbmap/stats.sh -Xmx10g in=103x_Sassafras_V1.0_with_Hi-C_0.4.hic.hap2.p_ctg.fasta > 103x_Sassafras_V1.0_with_Hi-C_0.4.hic.hap2.p_ctg.stats.txt
```

![image](https://github.com/AlaaSAhmed/Alaa_EPP531/assets/61908714/1dd62b6a-5087-4be0-b6fb-73736f9adbba)
![image](https://github.com/AlaaSAhmed/Alaa_EPP531/assets/61908714/e7972745-1d89-4dec-b12e-57f9d8aeb4eb)
