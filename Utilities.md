# Introduction
A helper tool is presented to help users to perform essential metagenomic analysis conveniently. This tool can be used after OPERA-MS assembly to identify bins, quality of bins, read classification and identification of novel species.

In OPERA-MS version 1.0 the following methods are included, binner, read concordance, bins evaluation, novel species analysis and data base creation (for read concordance and novel species analysis).

# Installation


```
python OPERA-MS-utils.py check_dependency
python OPERA-MS-utils.py utils_db -db kraken2 (default Kraken2 database for read-concordance)
python OPERA-MS-utils.py utils_db -db novel-species (default database run novel-species)
```


# Usage
## Binner:
Binning of OPERA-MS assembled contigs using Metabat2 and maxbin2. 
```
python OPERA-MS-utils.py binner --config <config file>
```
_Required parameters_:
```
-c, --config: OPERA-MS config file (generated after OPERA-MS run)
```
_Optional parameters_:
```
-m, --method: binning method (default: MetaBat2) {metabat2, maxbin2}
-t, --thread: Number of thread [default value in config file]
```
_Output_:<br><br>
Output bins in outdir_in_config/"binner_type (metabat,maxbin2,opera_ms_clusters)"/all. OPERA-MS bins are generated with OPERA-MS

## Read concordance
Using Kraken2 to classified raw reads with reference Kraken2 database. Output bins in outdir_in_config/read-concordance<br><br>

Output files: reads classification at species and genus level, output contains short read and long reads abundance
```
python OPERA-MS-utils.py read-concordance --config <config file>
```
_Required parameters_:
```
-c, --config:                 OPERA-MS config file (generated after OPERA-MS run)
```
_Optional parameters_:
```
-t, --thread:                 Number of thread [default value in config file]
-a, --abundance-threshold:    Lower percentage abundance threshold [default 0.1]
```
## bin evaluation
Using CheckM to evaluate metagenomic bins. Output in outdir_in_config/"binner_type (metabat,maxbin2,opera_ms_clusters)"/<br><br>

Output files: outdir_in_config/binner_type/bin_info.txt, binning qualities based on completeness and contamination, contig size, N50.

```
python OPERA-MS-utils.py bin-evaluation --config <config file>
```
_Required parameters_:
```
-c, --config:              folder containing bins (FASTA format)
```
_Optional parameters_:
```
-t, --thread:              Number of thread [default value in config file]
-b, --binner:              Bins for evaluation (default: MetaBat2) {metabat2, maxbin2, opera_ms_clusters}
-H, --high-qual-mags:      Completness and contamination values for high quality genomes (default: 90,5)
-M, --medium-qual-mags:    Completness and contamination values for medium quality genomes (default: 50,10)
```

## Novel-analysis
Identification of novel genomes from bins, with reference to known genome and taxonomic database. To be executed after binning and bins-evaluation. <br><br>

Output files: output_path/MAGs_info.txt

|ID|Status| Completness| Contamination|Size|#_contigs|Contig_N50|Longest_contig|Closest tax species|Closest tax genome|Distance to closest tax genome|Closest genome|Distance to closest genome|Novel status|Novel species ID|
|:---:|:---:|:---: |:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| sample1_bin.80 | HIGH | 100.0 | 0.81 | 2200888 | 2  | 1968356 | 1968356 | Collinsella_aerofaciens_E | GCF_001404695.1_genomic.fna.gz | 0.052117   | UMGS1597.fa.gz                            | 0.0370023  | KNOWN | NA |
| sample1_bin.8  | HIGH | 99.28 | 0.96 | 2184860 | 12 | 275744  | 473603  | Alistipes_putredinis      | GCF_000154465.1_genomic.fna.gz | 0.00645455 | 2318_XieH_2016__YSZC12003_35654__bin.7.fa | 0.0219276  | KNOWN | NA |
| sample2_bin.16 | HIGH | 99.33 | 0.69 | 2183735 | 21 | 240563  | 611603  | RUG013_sp001486445        | GCF_001486445.1_genomic.fna.gz | 0.0642645  | UMGS1293.fa.gz                            | 0.25242     | NOVEL | NS_135 |


```
python OPERA-MS-utils.py novel-species <config file(s)> --out <outdir>
```
_Required parameters_:
```

-o, --out:                  Output directory
```
_Optional parameters_:
```
-k, --known-species:        Mash sketch of known species reference genomes (default 
                            utils_db/small_newgut_segata.msh)
-x, --taxonomy-database:    Mash sketch of reference genomes with taxonomy info (default utils_db/genomes.msh)
-b, --binner:               Bins for novel analysis (default: MetaBat2) {metabat2, maxbin2}
-q, --mags-qual:            Quality of the MAGS used (default: high)
-c, --cluster-threshold:    Distance at which the genome will be clustered in the same species (default: 0.05)
-t, --threads:              Number of threads
```

## OPERA-MS-db
Creation of reference database for OPERA-MS assembly. User should provide a directories that contains all genome files, and a taxonomy file that describe the taxonomy information. The first column of the taxonomy file should contains the genome names identical to the genomes in the folder provided. Second column is the taxonomy information of the genome.

sample line: 
```
GCA_002506705.1_genomic.fna.gz    s__MGIIa-K1 sp002506705
```


```
python OPERA-MS-utils.py opera-ms-db --config <config file>
```
_Required parameters_:
```
-g, --genomes-dir:    Directory that contains genome files
-x, --taxonomy:       Species name of each genomes
-d, --db-name:        Database name
```
_Optional parameters_:
```
-t, --threads:        Number of threads [Default 2]
```

## utils-db

Creation of novel species analysis and read concordance database.

```
python OPERA-MS-utils.py utils-db --dbtype <db_type>
```
_Required parameters_:
```
-db, --dbtype:    Kraken2 or novel species analysis database {kraken2,novel-species}
```
## Check installation

Testing of required tools needed in tools_opera_ms/ for methods specified in utility section.
```
python OPERA-MS-utils.py check_dependency 
```

# Dependency
* python 3
  * pandas (1.0.3)
  * scikit-learn (0.22.2)

# Install dependencies
* pip install pandas==1.0.3
* pip install scikit-learn==0.22.2
