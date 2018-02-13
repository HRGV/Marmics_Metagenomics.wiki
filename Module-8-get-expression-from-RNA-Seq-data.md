# Annotated with RAST

# Call transcription values with kallisto

## Download the annotated genome as a genbank file
In the job details of a RAST annotated genome you can download a Genbank formatted file

## convert the genbank file into a fasta file of all coding sequences
To be able to quantify expression we need a gen database - a fasta file with all the genes as separate fasta sequences. We also want annotations for each gene in the description for each fasta sequence. This can be done with a little script called [genbank_to_fasta.py](https://github.com/arundurvasula/FPS-repository/blob/master/genbank_to_fasta.py)

    genbank_to_fasta.py -i YOUR_GENOME.gbk --out YOUR_GENOME_CDS.fasta -s nt -f CDS -q gene,product

-i gives your .gbk file
--out your output file
-s sequence type nt - nucleotide
-f features to be written, in our case CDS
-q descriptions to be added to the header, gene and gene product

## Fix your fasta headers
The RAST annotations have an annoying structure, you can fix the headers with a simple substution using sed

    sed 's/SEED:fig/XYZ/' YOUR_GENOME_CDS.fasta > YOUR_GENOME_CDS_fixed.fasta

Replace the XYZ with a shortcut for your symbiont - e.g. LVS for Leptonemella vicina symbiont

## Index for kallisto
To be able to use the gene database with kallisto, you need to index it. That only needs to be done once

    kallisto index -i YOUR_GENOME_CDS YOUR_GENOME_CDS_fixed.fasta

-i indicates the name of the index to be generated from the .fasta file

# Call expression with kallisto
[Kallisto](https://pachterlab.github.io/kallisto/) will quantify the transcription for the genes in the database using the total-RNA-Seq reads we generated. 

    kallisto quant -i YOUR_GENOME_CDS -o RNA-Seq-lib_on_YOUR_GENOME_CDS -b 100 --single RNA-Seq-lib.fastq.gz -l 300 -s 20 -t 6

-l gives fragment length of the library - you can get this from your sequencing center, in our case about 300
-s standard deviation of fragment length - in our case about 50
-t threads to be used, 6 is more than enough

In your output folder, you will find a file called abundances.tsv, that are your expression profiles


