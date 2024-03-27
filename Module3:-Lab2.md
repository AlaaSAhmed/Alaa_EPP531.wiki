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
```