# Metagenome quality control

We have looked at the metagenomes from a read quality and DNA compositional perspective using FastQC. Another critical point to evaluate for any library you work with is its taxonomic composition.

We want to address the simple question - What is in the library?

There are multiple tools available to analyse the composition of a metagenomic read set at the read level, we have selected two that are somewhat complementary in their approach.

**Kaiju** - it classifies the reads on the protein level against various databases. The most comprehensive database implemented for Kaiju are all bacterial, archaeal and small eukaryote sequences in nr. For detailed instructions how to install and run Kaiju, refer to their [[readme|https://github.com/bioinformatics-centre/kaiju/blob/master/README.md]].

_NOTE_ Kaiju only accepts fastq files that are uncompressed, but uncompressed read files are 3x as big and also prone to corruption. This can be solved by decompress the fastq.gz files on the fly using a pipe of a process substitution with the zcat command into the -i und -j option s that are the file handles for the paired end reads `<(zcat     2425_A_run375_CTCACCAA_S5_L006_R1_001_f.fastq.gz)`. The advantage of this piping is that in the process substitution we can control the number of reads fed to Kaiju by adding an internal pipe via `head -n #reads*4` as head only hands down the defined number of lines.

A final command set to run Kaiju on 100k test reads would be

    kaiju -f ../../databases/kaiju_nr/kaiju_db_nr_euk.fmi -t ../../databases/kaiju_nr/nodes.dmp -i <(zcat     2425_A_run375_CTCACCAA_S5_L006_R1_001_f.fastq.gz | head -n 400000) -j <(zcat 2425_A_run375_CTCACCAA_S5_L006_R2_001_f.fastq.gz | head -n 400000) -a greedy -e 5 -o 2425_A.100k.kaiju.out.txt

To analyze the taxonomic classification on a genus level, reporting all genera that are more than 0.1% abundant you need to run

    kaijuReport -n ../../databases/kaiju_nr/names.dmp -t ../../databases/kaiju_nr/nodes.dmp -i 2425_A.100k.kaiju.out.txt -o 2425_A.100k.kaiju.summary.txt -r genus -m .1

_Please do not run Kaiju with more than 1 million reads as this will not finish within our practical._

**phyloFlash** - it selects the SSU rRNA reads from all domains of life and classifies them against the latest SILVA database. It then takes the reads, reconstructs full length SSU genes from the reads and again classifies those.


