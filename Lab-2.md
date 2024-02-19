## Introduction of Command Line (Cont'd)

1. Download the Arabidopsis Genome.
```
wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
```

2. Unzip/Decompress the file
```
gunzip TAIR10_chr_all.fas.gz
```

3. See What the genome looks like.
```
less TAIR10_chr_all.fas
```

4. Count the number of chromosomes.
```
grep "Chr" TAIR10_chr_all.fas | wc -l
```

5. Download the Protein Sequences.
```
wget https://www.arabidopsis.org/download_files/Sequences/Araport11_blastsets/Araport11_pep_20220914.gz
gunzip Araport11_pep_20220914.gz
```

## Introduction to Blast

6. Loading the program "Blast" and download the Zebrafish protein sequences.
```
spack load blast-plus
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
gunzip zebrafish.1.protein.faa.gz
```

7. Make database for blast.
```
makeblastdb -in zebrafish.1.protein.faa -dbtype prot
```

8. Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database.
```
blastp -query ../Lab_1/Data/mgProteome.fasta -db zebrafish.1.protein.faa -out zebravsMG.txt
```

9. Discuss the results: 

* The highest alignment score is 60, which makes sense due to the huge taxonomic gap between zebrafish and _Mycoplasma genitalium_. 

10. Run the same commands using program "Diamond".
```
# load diamond
spack load diamond@2.0.15

# make database
diamond makedb --in zebrafish.1.protein.faa -d zebrafish

# run blastp query
diamond blastp -d zebrafish.dmnd -q ../Lab_1/Data/mgProteome.fasta -o Zebra_MG_dmnd.txt
```
