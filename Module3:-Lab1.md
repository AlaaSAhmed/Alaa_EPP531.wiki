# Genome Assessment

This lab has been executed as part of group work.

## BUSCO Analysis

```
mkdir Busco
cd Busco
```
### Symbolically linking the fasta file to the cwd
```
/pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta
```
## Removing Mitochondrial and Chloroplast genomes from the assembly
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