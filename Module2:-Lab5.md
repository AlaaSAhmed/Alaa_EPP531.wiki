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
Note: I have not run SyRi myself, but my group did.

To start, create a new directory
```
mkdir Syri
cd Syri
```

Link the fasta files required

```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/*.fa .
```

Align them together
```
spack load minimap2
minimap2 -ax asm5 -t 5 hap1_subset_9.fa hap1_subset_9.fa > hap1-vs-hap2.sam
```

Covert the SAM files to BAM and remove the SAM (for long-term storage, as it is much smaller)
```
spack load /r67sol
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
rm hap1-vs-hap2.sam
```

Run SyRi on the BAM
```
singularity exec -B $PWD /sphinx_local/images/syri_1.6.3--py38hdbdd923_2.sif syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
```

Make a text file that includes the names of all the fasta files 
```
nano genomes.txt

# inside the file paste the following
hap1_subset_9.fa        Hap1_Chr09
hap2_subset_9.fa        Hap2_Chr09
```

Plot the figure with plotsr

```
#Install plotsr with conda
conda create -n plotsr
conda activate plotsr
conda install bioconda::plotsr

#Run Plotsr
plotsr --sr syri.out --genomes genomes.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300

conda deactivate
```