# 3D-DNA

Note: This part was run by my teammate, Jackson


In `Lab_8/` directory- 
```
mkdir 3D-DNA
cd 3D-DNA
```
Linking the fasta and juicer output- 
```
ln -s Path_to/Juicer/aligned/merged_nodups.txt .
ln -s Path_to/Juicer/references/*fasta .
```

load parallel
```
spack load /acgsl7y
```
Run 3D-DNA
```
bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline.sh ../MT_CP_removal/Sassafras_hap1_no_organelles.fasta merged_nodups.txt
```
Finalizing 3D-DNA by running this script-

```
bash /pickett_shared/software/3d-dna-201008/finalize/finalize-output-w-stats.sh \
        -c 12 \ #no. of chromosomes
        -s 15000 \ #tiny_thresholds
        -l Your_Assembly \
        Your_Assembly.final.cprops \
        Your_Assembly.final.asm \
        Your_Assembly.final.fasta \
        final \
        >& assembly-CP_filtered.fasta.filtered.out
```

## SyRi

```
mkdir Syri
cd Syri
```

*analysis in progress*