# Metagenome quality control

We have looked at the metagenomes from a read quality and DNA compositional perspective using FastQC. Another critical point to evaluate for any library you work with is its taxonomic composition.

We want to address the simple question - What is in the library?

There are multiple tools available to analyse the composition of a metagenomic read set at the read level, we have selected two that are somewhat complementary in their approach.

**Kaiju** - it classifies the reads on the protein level against severl available databases. The most comprehensive database implemented for Kaiju are all bacterial, archaeal and small eukaryote sequences in nr. For detailed instructions how to install and run Kaiju, refer to their [[readme|https://github.com/bioinformatics-centre/kaiju/blob/master/README.md]].

_NOTE_ Kaiju only accepts fastq files that are uncompressed, but uncompressed read files are 3x as big as the .gz files and also prone to corruption. This can be solved by decompressing the fastq.gz files on the fly using a pipe (actually a process substitution because is uses brackets) with the zcat command into the -i und -j option s that are the file handles for the paired end reads `<(zcat     2425_A_run375_CTCACCAA_S5_L006_R1_001_f.fastq.gz)`. The advantage of this piping is that in the process substitution we can control the number of reads fed to Kaiju by adding an internal pipe via `head -n #reads*4` as head only hands down the defined number of lines.

A final command set to run Kaiju on 100k test reads would be

    kaiju -f ../../databases/kaiju_nr/kaiju_db_nr_euk.fmi -t ../../databases/kaiju_nr/nodes.dmp -i <(zcat     2425_A_run375_CTCACCAA_S5_L006_R1_001_f.fastq.gz | head -n 400000) -j <(zcat 2425_A_run375_CTCACCAA_S5_L006_R2_001_f.fastq.gz | head -n 400000) -a greedy -e 5 -o 2425_A.100k.kaiju.out.txt

-f sets the database file  
-t sets the taxonomy tree database  
-i and -j take the read1 and read2 files, we pipe into them  
-a sets the run mode, greedy is the more specific one  
-e sets the mismatches that are allowed, 5 is a good recommendation.  
-o sets the output file  

To analyze the taxonomic classification on a genus level, reporting all genera that are more than 0.1% abundant you need to run

    kaijuReport -n ../../databases/kaiju_nr/names.dmp -t ../../databases/kaiju_nr/nodes.dmp -i 2425_A.100k.kaiju.out.txt -o 2425_A.100k.kaiju.summary.txt -r genus -m .1

-n sets the taxonomic names database
-t sets the taxonomy tree database
-i sets the Kaiju output file to analyze
-o sets the classification output file
-r sets the taxonomic level, we use genus here, could be species to phylum
-m sets a cutoff of minimum % a taxon has to reach in the dataset to be reported, we use 0.1%

_Please do not run Kaiju with more than 1 million reads as this will not finish within our practical._

**phyloFlash** - it selects the SSU rRNA reads from all domains of life and classifies them against the latest SILVA database. It then takes the reads, reconstructs full length SSU genes from the reads and again classifies those. For detailed instructions how to install and run phyloFlash, refer to their [[readme|https://github.com/HRGV/phyloFlash]].

phyloFlash is called with

      phyloFlash.pl -lib 2425_A -read1 2425_A_run375_CTCACCAA_S5_L006_R1_001_f.fastq.gz -read2 2425_A_run375_CTCACCAA_S5_L006_R2_001_f.fastq.gz -CPUs 10 -readlength 150 -skip_emirge


-lib defines the library name, this is used for all output files.
-read1 and -read2 define the paired end reads, they can be .gzipped
-CPUs sets the number of CPUs to 10, this is important as we are sharing a big machine and do not want to be greedy
-readlength sets the readlength of the library
-skip_emirge skips the emirge module because it simply is not installed.

the results are summarized in a file called LIBRARY.phyloFlash 
we can display them with 

     cat 2425_A_100k.phyloFlash
