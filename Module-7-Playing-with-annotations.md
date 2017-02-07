# Play with rRNAs
## run barrnap
lets run barrnap to find the rRNAs in the genome bins

     barrnap YOURFASTA.fasta 

## run a loop on all files
If we use a for loop we can automatically do this for all the fasta files in the directory

     for n in *.fasta; do barrnap $n; done

##inspect headers to look at the coverages of all contigs
SPAdes encodes both length and Coverage in the header of a scaffold
e.g. >NODE_60803+_length_9320_cov_122.682

you can get the headers of a fasta file with 

     grep '>' YOURFASTA.fasta

To find out what the copy numbers of your rRNA operons are you can now as one way find out what the coverage of the larger parts of the genomes are using the information encoded in the headers and compare those coverages to the coverages of the contigs with the rRNA operons

we could take the headers, sort them by length, take the longest 100 contigs, get the reported coverage, cut the coverage to the number before the comma and sort those numbers to see the coverages of the longest 100 contigs. 
If the coverages are in the same ballpark range, we could argue that we have a copy number of 1

      for n in *.fasta; do echo $n; cat $n | grep '>' | sort -t '_' -k4 -rh | head -n 100 | cut -d '_' -f6 | cut -d '.' -f1 | sort -n; done

## _ALTERNATIVE_ plot the bins using brandons gblite
we can use bbmap with the reads of the file to get the coverage, GC etc. check out the screte bbmap helper page for instructions!

We could then look where the contig falls compared to the cloud of other contigs.

#play with tRNAs
##Aragorn
_Aragorn_ is Arathorn's sun, but also a neat program to search for tRNAs

     aragorn YOURFASTA.fasta 

If you want to know how many tRNAs are in a given fasta file, you could use line counting on all reported tRNA sequence headers

     aragorn -t -fon YOURFASTA.fasta | grep '>' | wc -l

Now because we are lazy we want the work done by the machine!

     for n in *.fasta; do echo $n; aragorn -t -fon $n | grep '>' | wc -l; done

##do we have all tRNAs?
The headers of the fasta files also contain the amino acid the tRNA serves for, we could use this list and some sorting and counting to get the numbers of amino acids that are encoded for.

We 
could solve this with a little loop where 
* we report the file we are working on and then

* take the headers  
* get the part that codes for the amino acid  
* cut away the tRNA-  
* and the codon  
* then sort them into a uniqe list   
* and finally we count the lines from this list

all of this can be done with _grep_, _cut_, _sort_ and _wc_

     for n in *.fasta; do echo $n; aragorn -t -fon $n | grep '>' | cut -d' ' -f2 | cut -d'-' -f2 | cut -d '(' -f1 |sort -u |wc -l; done

#CDS prediction
##prodigal
_prodigal_ predicts coding sequences of a multifasta file and can e.g. write a genbank or gff file for these annotations. 

    prodigal -i YOURFASTA.fasta -f gff -o YOURFASTA.gff

A powerful toolset to work with genomic annotations are the bedtools suite. They can read annotation files and the corresponding .fasta files and process them in various ways - <http://bedtools.readthedocs.io/en/latest/>

'bedtools nuc' profiles the nucleotides sequences annotated and e.g. calculates their length or GC content.

##What are the longest proteins?

To search for the longest proteins encoded and then extract those gene products one could e.g.

find the longest genes for all the bins

     for n in *.fasta; do echo $n;bedtools nuc -fi $n -bed $n.gff | sort -k18 -n -r | head -n 1 >  ${n}_longest.gff; done

then get the IDs of those genes

     for n in *longest*; do cat $n | cut -f9 | cut -d';' -f1 > ${n}.ID; done

get the fasta header for the peptide sequences of those genes

     for n in *.ID; do grep -f $n ${n%_longest.gff.ID}.faa | cut -d ' ' -f1 | sed 's/>//' > $n.list; done

use the fasta headers to extract those genes

     for n in *.ID; do faSomeRecords ${n%_longest.gff.ID}.faa $n.list ${n%_longest.gff.ID}.longest_gene.faa; done

To get an idea what those massive genes are doing you could search for related sequences in databases e.g using BLAST - https://blast.ncbi.nlm.nih.gov/