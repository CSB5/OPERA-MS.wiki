OPERA-MS can be used using a configuration file that indicates the path to the input files and the options used for the assembly.
The commands to process the test dataset are:
```
cd OPERA-MS/test_files
perl ../OPERA-MS.pl test.config 2> log.err
```
The configuration file is formatted as follows:

~~~~
#One space between OPTION and VALUE
<OPTION1> <VALUE1> 
<OPTION2> <VALUE2>
...
<OPTION2> <VALUE3>
~~~~

### Essential parameters

- **ILLUMINA_READ_1** : `illum_read1.fq.gz` - Path to the first read for Illumina paired-end read data

- **ILLUMINA_READ_2** : `illum_read2.fq.gz` - Path to the second read for Illumina paired-end read data

- **LONG_READ** : `long-read.fq` - Path to the long-read fastq file obtained from either Oxford Nanopore, PacBio or Illumina Synthetic Long Read sequencing

- **OUTPUT_DIR** : `results` - Directory where OPERA-MS results will be outputted

### Optional parameters 

- **REF_CLUSTERING**  : `default: YES` - Whether reference level clustering should be performed (YES) or skipped (NO)

- **STRAIN_CLUSTERING** : `default: YES` - Whether strain level clustering should be performed (YES) or skipped (NO)

- **POLISHING** : `default: NO` - Whether the assembly should be polished (currently using [Pilon](https://github.com/broadinstitute/pilon/wiki)). The polished contigs can be found on contig.polished.fasta

- **LONG_READ_MAPPER** : `default: blasr` - Software used for long-read mapping i.e. blasr or minimap2

- **KMER_SIZE** : `default: 60` - Kmer value used to assemble contigs

- **CONTIG_LEN_THR** : `default: 500` - Contig length threshold for clustering; contigs smaller than CONTIG_LEN_THR will be filtered out

- **CONTIG_EDGE_LEN** : `default: 80` - During contig coverage calculation, number of bases filtered out from each contig end, to avoid biases due to lower mapping efficiency

- **CONTIG_WINDOW_LEN** : `default: 340` - Window length in which the coverage estimation is performed. We recommend using CONTIG_LEN_THR - 2 * CONTIG_EDGE_LEN as the value

- **CONTIGS_FILE** : `contigs.fa` - Path to the contig file, if the short-reads have been assembled previously

- **NUM_PROCESSOR** : `default : 2` - Number of processors to use (note that 2 is the minimum)

