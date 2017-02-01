# Metagenome quality control

We have looked at the metagenomes from a read quality and DNA compositional perspective using FastQC. Another critical point to evaluate for any library you work with is its taxonomic composition.

We want to address the simple question - What is in the library?

There are multiple tools available to analyse the composition of a metagenomic read set at the read level, we have selected two that are somewhat complementary in their approach

**Kaiju** - it classifies the reads on the protein level against various databases. The most comprehensive database is all bacterial, archaeal and small eukaryote sequences in nr.

    kaiju -f ../../databases/kaiju_nr/kaiju_db_nr_euk.fmi -t ../../databases/kaiju_nr/nodes.dmp -i <(zcat     2425_A_run375_CTCACCAA_S5_L006_R1_001_f.fastq.gz | head -n 400) -j <(zcat 2425_A_run375_CTCACCAA_S5_L006_R2_001_f.fastq.gz | head -n 400) -a greedy -e 5 -o 2425_A.100.kaiju.out.txt

    kaijuReport -n ../../databases/kaiju_nr/names.dmp -t ../../databases/kaiju_nr/nodes.dmp -i 2425_A.100.kaiju.out.txt -o 2425_A.100.kaiju.summary.txt -r family -m 1

**phyloFlash** - it selects the SSU rRNA reads from all domains of life and classifies them against the latest SILVA database. It then takes the reads, reconstructs full length SSU genes from the reads and again classifies those.


