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

OR... just use an existing script:

./downsample.sh for example from https://github.com/Clinical-Genomics/downsampling

I needed to modify the script since zcat wasn't working properly. I replaced zcat with gunzip -c and it worked like a charm.

Usage:

    ./downsample.sh [-2] indir outdir reads [total reads]

Test case:

    ./downsample_gunzip.sh small_test small_output 100000

Full data:

    ./downsample_gunzip.sh trimmed trimmed_downsampled 100000






