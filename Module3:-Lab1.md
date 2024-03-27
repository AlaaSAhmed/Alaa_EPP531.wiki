# Genome Assessment

This lab has been executed as part of group work.

## BUSCO Analysis

```
mkdir Busco
cd Busco
```
### Symbolically linking the fasta file to the cwd
```
ln -s /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta .
```
### Checking if BUSCO is loaded by Singularity, then running it
in the Busco conda environment-
```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco --help

singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results
```
## Removing Chloroplast genome from the assembly
```
mkdir 2_MT_CP_removal
cd 2_MT_CP_removal/

ln -s ../../Lab_4/2_Assignment/ccamphora_mitochondria.fasta
ln -s ../../Lab_4/2_Assignment/salbidum_chloroplast.fasta
```
### Mapping our assembly to the Sassafras chloroplast genome
```
spack load minimap2
minimap2 -t 5 -x asm5 salbidum_chloroplast.fasta /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta > Sassafras_cp_alignment.paf
```

### Copy the python scripts to the cwd
```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/find_scaffolds_by_paf_coverage.py .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/remove_contigs_by_name.py .
```
### Find the list of mapping scaffolds 
```
# load pandas if needed 
spack load py-pandas

python3 find_scaffolds_by_paf_coverage.py Sassafras_cp_alignment.paf > Sassafras_cp_alignment_list.txt
```
### Remove the mapping cp contigs

```
python remove_contigs_by_name.py Sassafras_cp_alignment_list.txt /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta
mv /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta.filtered ./Sassafras_CP_filtered.fasta
```
## Removing Mitochondrial genome from the chloroplast-filtered assembly

Here, we will do almost the same as we did in the previous step-

### Map the chloroplast-filtered assembly to Ccamphora mitochondrial genome
```
# load minimap2, in case it's not already loaded
spack load minimap2

minimap2 -t 5 -x asm5 ccamphora_mitochondria.fasta Sassafras_CP_filtered.fasta > Sassafras_cpfltrd_mt_alignment.paf
```

### Find the list of mapping scaffolds

```
python3 find_scaffolds_by_paf_coverage.py Sassafras_cpfltrd_mt_alignment.paf > Sassafras_cpfltrd_mt_alignment_list.txt
```

### Remove the mapping contigs

```
python remove_contigs_by_name.py Sassafras_cpfltrd_mt_alignment_list.txt Sassafras_CP_MT_filtered.fasta
mv Sassafras_CP_filtered.fasta.filtered Sassafras_CP_MT_filtered.fasta
```