## Juicer
In `Lab_6/` directory-

```
mkdir Juicer
cd Juicer/

# Hap 1
mkdir hap1
cd hap1/

mkdir references
cd references/
ln -s Sassafras_CP_MT_filtered.fasta

# indexing
spack load /be6uuqp
bwa index Sassafras_CP_MT_filtered.fasta
cd ../

mkdir restriction_sites
cd restriction_sites/
python /pickett_shared/software/juicer-1.6/misc/generate_site_positions.py DpnII sassafrass_hap1.p_ctg ../references/Sassafras_CP_MT_filtered.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' sassafrass_hap1.p_ctg_DpnII.txt > sassafrass_hap1.p_ctg_DpnII.chrom.sizes
cd ..


mkdir fastq
cd fastq/
ln -s /pickett_sphinx/projects/EPP531_AGA/alaa/Lab_3/1_Data/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/alaa/Lab_3/1_Data/salbidum01_1334141_S3HiC_R2.fastq.gz .
cd ..

# This part was run by my team member, Jesse 

bash /pickett_shared/software/juicer-1.6/AWS/scripts/juicer.sh \
        -g sassafrass_hap1.p_ctg \
        -D /pickett_shared/software/juicer-1.6/AWS/ \
        -t 10 \
        -d /pwd/Juicer/hap1/ \
        -z ./references/Sassafras_CP_MT_filtered.fasta \
        -p ./restriction_sites/sassafrass_hap1.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/sassafrass_hap1.p_ctg_DpnII.txt

```