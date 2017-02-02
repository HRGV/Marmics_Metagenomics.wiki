#Lets assemble!

__NOTE__ the read files are the files that end in fastq.gz

the read files are in /scratch/group-X/raw_files/

##create a script file

    touch MYSCRIPT.sh

##edit the text file

there are various text editing programs available, the most common one is nano.

    nano MYSCRIPT.sh


##run the script

    sh MYSCRIPT.sh

##comments

comments can be inserted with \# character


## lets be lazy and define some variables

    lib=1385_A
    readlimit=10000
## trim the reads
You trim adapters from the left then from the right, in two separate runs.

To be able to trim we need a reference file for the adapters - the adapters.fa file. You can find the file in your Marmics lecture folder. For convenience, you can create a softlink in you local folder that points to that file.

    ln -s /bioninf/transfer/Marmics_SPMG2017/lecture_5_assembly/adapters.fa . 

**We only use a subset of the reads for the test runs. we do this by using the reads switch with the $readmlimit**

    bbduk.sh ref=adapters.fa interleaved=t ktrim=l minlength=36 mink=11 hdist=1 in=./${lib}_all_R1.fq.gz in2=./${lib}_all_R2.fq.gz out=${lib}_all_fr_ktriml.fq.gz overwrite=t reads=$readlimit

In the second adapter trimming run we can also get the quality trimming done, here to a minimal quality of 2 and we set a minimal length of 50

    bbduk.sh ref=/opt/extern/bremen/symbiosis/tools_HGV/adapters.fa interleaved=t ktrim=r trimq=2 qtrim=rl minlength=50 mink=11 hdist=1 in=${lib}_all_fr_ktriml.fq.gz out=${lib}_all_fr_ktrimlr_q2.fq.gz overwrite=t

## assemble the reads

we assemble using spades, but we share, taking only 10 processors and 256 GB of RAM at max.

    as=${lib}_SP310; #rename for your assembly name of choice
    spades.py -k 21,33,55,77 -o $as --12 ./${lib}_all_fr_ktrimlr_q2.fq.gz -t 10 -m 256 --phred-offset 33;

## **OPTIONAL** kmer spectral analysis

    cd /opt/extern/bremen/symbiosis/grmber/data/1385/$lib/;
    bbnorm.sh in=${lib}_all_R1.fq.gz in2=${lib}_all_R2.fq.gz  hist=${lib}_all_khist.txt peaks=${lib}_all_khist_peaks.txt threads=12 passes=1;

You can now plot the kmer histogram file on a log/log plot and analyze it, e.g. using R or Calc or Excel. Compare this to the peaks analysis performed by bbduk.

Then you can remove all reads with kmer counts below a cutoff defined with highbindepth

    bbnorm.sh -Xmx64g in=../trimmed/${lib}_all_fr_ktrimlr_q2.fq.gz lowbindepth=10 highbindepth=25 outhigh=${lib}_all_fr_ktrimlr_q2_k31higher25.fq.gz passes=1 threads=24 overwrite=t;



