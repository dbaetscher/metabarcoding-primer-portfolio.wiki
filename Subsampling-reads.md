Using seqtk:
8 May 2021

From the info git pg: https://github.com/lh3/seqtk

      seqtk sample -s100 read1.fq 10000 > sub1.fq
      seqtk sample -s100 read2.fq 10000 > sub2.fq

Here, the -s100 refers to a seed, which critically, must stay consistent across reads for the same sample.

This example shows subsampling 10,000 reads per sample.

*NOTE: this doesn't work on gzipped files.

Unzip all of the test files:

    (base) dianabaetscher@mbari2342 test % pigz -d *.fq.gz


Make this a script that can be run across all samples:

seqtk sample -s100 {i}.fq 10000 > {i}.fq

OR... just use an existing script (which takes, as input, the gzipped files):

./downsample.sh for example from https://github.com/Clinical-Genomics/downsampling

I needed to modify the script since zcat wasn't working properly. I replaced zcat with gunzip -c and it worked like a charm.

Usage:

    ./downsample.sh [-2] indir outdir reads [total reads]

Test case, from the workdir/

    ./downsample_gunzip.sh small_test small_output 100000


There's an issue in that code somewhere, such that it doesn't produce output files with the same wildcard structure as the input files.
Time to go bug-hunting.

Actually, even more bizarre, it seems this is the intended behavior. 

    "The output file name will be the first file name in the input directory matched with above mentioned patterns."

So maybe I need to modify the script more heavily if what I actually want are individual downsampled output files for each input file.

    ./downsample_gunzip_outfile.sh small_test small_output 100000


Full data:

    ./downsample_gunzip.sh trimmed trimmed_downsampled 100000



## New approach

simple script to just do what I want.

But, because it zips and unzips files, it kinda chokes on the whole dataset.

So, subsetting by locus?

Test using aquaF2 to see how long it takes: beginning at 1332 done by 1339. Not terrible. Just keep track...

the command is consistent:

    ./quick_downsample_seqtk.sh subsampled 100000 100




Okay, more details:

To begin the session (and get seqtk to work):

    source ~/.bash_profile

Working directory:

    /Volumes/Passport_5T_2021/workdir/trimmed/locus_downsampling

with the downsampled files in:

    /Volumes/Passport_5T_2021/workdir/trimmed/locus_downsampling/downsampled


primers to downsample:
aquaF3
fishminiA
fishcoilbc
18Sn4
plankCOI
18SSSU3
mifish
shark474
minibar
aquaF2
short28S
cep
nsCOIF0
sharkCOImini
ceph16S
16SH1
crust16S


And the samples needed:
FRP
VRP



Now the goal is to push those files over to Nina's server to run our pipeline for re-analysis.


Also, reframe the dual purposes of identifying the best set of teleost-specific primers as well as determining how many additional taxon-specific primers (for elasmobranchs, crustaceans, and cephalopods) are needed to identify those species in our reference DNA pool.







