# Find rRNAs
## run barrnap
lets run barrnap to find the rRNAs in the genome bins

     barrnap YOURFASTA.fasta 

## run a loop on all files
If we use a for loop we can automatically do this for all the fasta files in the directory

     for n in *.fasta; do barrnap $n; done

#inspect headers to look at the coverages
SPAdes encodes both length and Coverage in the header of a scaffold
e.g. >NODE_60803+_length_9320_cov_122.682

you can get the headers of a fasta file with 

     grep '>' YOURFASTA.fasta

To find out what the copy numbers of your rRNA operons are you can now as one way find out what the coverage of the larger parts of the genomes are using the information encoded in the headers and compare those coverages to the coverages of the contigs with the rRNA operons

we could take the headers, sort them by length, take the longest 100 contigs, get the reported coverage, cut the coverage to the number before the comma and sort those numbers to see the coverages of the longest 100 contigs. 
If the coverages are in the same ballpark range, we could argue that we have a copy number of 1

      for n in *.fasta; do echo $n; cat $n | grep '>' | sort -t '_' -k4 -rh | head -n 100 | cut -d '_' -f6 | cut -d '.' -f1 | sort -n; done

#plot the bins using brandons gblite
we can use bbmap with the reads of the file to get the coverage, GC etc.


We could then look where the 
