## Introduction to Command Line (1)

1. Create a new screen named "LAB_1".
```
screen -S Lab_1
```
2. Create a new directory named "Commandline_Lab".
```
mkdir Commandline_Lab
```

3. Change into the directory you just created.
```
cd Commandline_Lab
```

4. Check the contents of the directory.
```
ls
```

5. Make a text file named "Text_1.txt" and write "Welcome to Applied Genome Analytics" into it.
```
nano Text_1.txt

echo "Welcome to Applied Genome Analytics!"
```

6. Save the file.
```
# ctrl+x then type y
```

7. Rename the file to "Myfile_1.txt".
```
mv Text_1.txt Myfile_1.txt
```

8. Export the file from Sphinx to your Local computer.
```
# from local terminal
scp aahmed26@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/alaa/Commandline_Lab/Myfile_1.txt ./Desktop/
```

9. Delete the file "Myfile_1.txt".

```
rm Myfile_1.txt
```

10. Import the file "Myfile_1.txt" from local to Sphinx.
```
# from local terminal
scp ./Desktop/Myfile_1.txt aahmed26@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/alaa/Commandline_Lab/Myfile_1.txt
```

11. Download the data onto your computer from [here](https://drive.google.com/drive/folders/16h_3oraFxa86hLOPIledpJvVLznD1qlj?usp=sharing)

12. Import the folder to the current working directory.
```
scp -r Data/ aahmed26@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/alaa/Commandline_Lab/
```

13. count the number of files in the folder.
```
ls | wc -l
```

14. Peek into the file named "mgGenes.txt".
```
less mgGenes.txt
```

15. Count the number of genes in the file "mgGenes.txt".
```
cat mgGenes.txt | grep "MG_" | wc -l
# there are 524 genes
```

16. List the first 10 and last 10 lines of file "mgGenes.txt".
```
head -n 10 mgGenes.txt
tail -n 10 mgGenes.txt
```

17. Count the no. of genes on positive strand in "mgGenes.txt".
```
cat mgGenes.txt | grep "+" | wc -l
#it is 299
```

18. Count the no. of genes on negative strand in "mgGenes.txt".
```
cat mgGenes.txt | grep "-" | wc -l
# it is 227
```

19. Compare it to the number of gene.
```
Let x=299+227; echo $x
# it is 526 (more than the number of genes!)
```

20. Find the flaw.
```
cut -f 5 mgGenes.txt | grep "-"
# some gene names have a "-" in them
```

21. Edit the file "mgGenes.txt". in the text editor and repeat step 17 & 18 and count the number of genes again.
```
sed -i 's/rpmG-2/rpmG_2/g' mgGenes.txt
sed -i 's/polC-2/polC_2/g' mgGenes.txt
cut -f 5 mgGenes.txt | grep "-"
grep "-" mgGenes.txt | wc -l

# now the numbers add up!
```

22. Extract the "+" genes excluding the gene names into new file "Plus_genes.txt".
```
awk '$4 = "+" {print $1, $2, $3, $4}' mgGenes.txt > Plus_genes.txt
```

23. Extract the "-" genes excluding the gene names into new file "Minus_genes.txt".
```
awk '$4 = "-" {print $1, $2, $3, $3}' mgGenes.txt > Minus_genes.txt
```

24. Count the number of genes again in both the files.
```
wc -l Plus_genes.txt
wc -l Minus_genes.txt
```

25. Extract line 250 from the file "mgGenes.txt".
```
head -n 250 mgGenes.txt | tail -n 1
```

26. Exit the screen.
```
# ctrl+a+d
```