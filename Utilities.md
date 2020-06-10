# Introduction
A helper tool is presented to help users to perform essential metagenomic analysis conveniently. This tool can be used after OPERA-MS assembly to identify bins, quality of bins, read classification and identification of novel species.

In OPERA-MS version 1.0 the following methods are included, binner, read concordance, bins evaluation, novel species analysis and data base creation (for read concordance and novel species analysis).

# Installation
After cloning the repository, most of the tools required should be functional, a way to check is to execute the following command.
```
python OPERA-MS-UTILS.py check-dependency
```
If one tool is not functional, please refer to the [**install dependencies**](#install-dependencies) section for a detail installation guide.

To use the [**read-concordance**](#read-concordance) and [**novel-species**](#novel-species) tools, it is required to download tool specific databases  using the following commands:
```
# read-concordance analysis database
python OPERA-MS-UTILS.py utils-db --dbtype read-concordance
# novel-species analysis database
python ../OPERA-MS-UTILS.py utils-db --dbtype novel-species
```

# Usage

All the OPERA-MS-UTILS commands are using the config file **out_dir/opera-ms-utils.config** which is automatically generated during the OPERA-MS run. Refer to [Configuration file](https://github.com/CSB5/OPERA-MS/wiki/Configuration-file) for a complete description of that file.
To test OPERA-MS-UTILS commands on the OPERA-MS test file, simply use the following commands: 
```
cd  test_files
# read-concordance analysis
python ../OPERA-MS-UTILS.py read-concordance --config RESULTS/opera-ms-utils.config
# bin-evalutation analysis
python ../OPERA-MS-UTILS.py bin-evaluation   --config RESULTS/opera-ms-utils.config \
                                             --binner opera_ms_clusters
#novel-species identification analysis
python ../OPERA-MS-UTILS.py novel-species RESULTS/opera-ms-utils.config \
                                             --out novel_species \
                                             --binner opera_ms_clusters
```
Notice that we do not provide a test for the **binner** command as the short-read coverage of the **test_files** are too low for **metabat2** and **maxbin2** to provide meaningful results.

# OPERA-MS-UTILS commands


## opera-ms-db
Creation of custom genome database used during the OPERA-MS reference based clustering. The generation process requires a  directory containing all the database genome files, and a file indicating the genome file names (as in the directory) and their taxonomy (only species level is required). As an example, you can find the (taxonomy file)[] used to generate the OPERA-MS default database from the [GTDB representative genomes](https://data.ace.uq.edu.au/public/gtdb/data/releases/release89/89.0/gtdb_r89_rep_genomes.tar.gz).

_Usage_
```
python OPERA-MS-utils.py opera-ms-db --genomes-dir <genomes> \
                                     --taxonomy <taxonomy.txt> \
                                     --db-name <DB>
```
_Required parameters_
```
-g, --genomes-dir:    Directory that contains genome files
-x, --taxonomy:       Species name of each genomes
-d, --db-name:        Database name
```
_Optional parameters_
```
-t, --threads:        Number of threads [Default 2]
```

## read-concordance
QC that compute the correlation between the genus/species abundance profile of long and short read. The tools use [**kraken2**]() to compute the abundance profiles.<br><br>

__Usage__
```
python OPERA-MS-utils.py read-concordance --config <config file>
```
_Required parameters_
```
-c, --config:                 OPERA-MS config file (generated after OPERA-MS run)
```
_Optional parameters_
```
-t, --thread:                 Number of thread [default value in config file]
-a, --abundance-threshold:    Lower percentage abundance threshold [default 0.1]
```
_Output_<br><br>
The results files will be located in **out_dir/read-concordance/** and will contain the kraken2 abunance profile for both read technologies, reads classification at species and genus level, output contains short reads and long reads abundance comparison for each species. **correlation_value.txt**, provides Pearson correlation and species and genus level between long and short reads

## binner
Binning of OPERA-MS assembled contigs using [MetaBAT2](https://bitbucket.org/berkeleylab/metabat/src/master/) and [MaxBin2](https://sourceforge.net/projects/maxbin2/files/)
```
python OPERA-MS-utils.py binner --config <config file>
```
_Required parameters_:
```
-c, --config:         OPERA-MS config file (generated after OPERA-MS run)
```
_Optional parameters_:
```
-t, --thread:         Number of thread [default value in config file]
-m, --method:         binning method (default: MetaBat2) {metabat2, maxbin2}
-s, --sample-name:    provide this if the name of the output folder is not the name of the sample

```
_Output_:<br><br>
**out_dir/"binner_type(metabat,maxbin2,opera_ms_clusters)"/all**. OPERA-MS bins are generated with OPERA-MS

## bin-evaluation
Using CheckM to evaluate metagenomic bins. Output in outdir_in_config/"binner_type (metabat,maxbin2,opera_ms_clusters)"/<br><br>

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
_Output_:<br><br>
**out_dir/binner_type/**, **high_quality** and **medium_quality** directories contain high and medium quality bins respectively. **bin_info.txt** summarized binning qualities bins information.


## novel-species
Identification of novel genomes from bins, with reference to known genome [Pasolli et al](https://www.sciencedirect.com/science/article/pii/S0092867419300017), [Almeida et al](https://www.nature.com/articles/s41586-019-0965-1) and taxonomic database [GTDB](https://gtdb.ecogenomic.org/). A representative genome from each species is used.<br><br>

For each bin  the closest genome is found using mash distance. Novel genome is defined with the closest genome to the reference with distance > threshold (default 0.05). Finally the novel genomes are then clustered with single linkage hierachical clustering with cutting threshold (default 0.05)

To be executed after binning and bins-evaluation. <br><br>

_Output_:<br><br>
**out_path/MAGs_info.txt** sample output:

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
-b, --binner:               Bins for novel analysis (default: MetaBat2) {metabat2, maxbin2}
-q, --mags-qual:            Quality of the MAGS used (default: high)
-c, --cluster-threshold:    Distance at which the genome will be clustered in the same species (default: 0.05)
-t, --threads:              Number of threads
```

# Dependencies
* python 3
  * [pandas](https://pandas.pydata.org/) (tested with version 1.0.3)
  * [scikit-learn](https://scikit-learn.org/stable/) (tested with version 0.22.2)
* [Mash](https://github.com/marbl/Mash) - (tested with version 2.2)
* [Kraken](https://github.com/DerrickWood/kraken2) - (tested with version 2.0.7)
* [MetaBAT2](https://bitbucket.org/berkeleylab/metabat/src/master/) - (tested with version 2.12.1)
* [MaxBin](https://sourceforge.net/projects/maxbin2/files/) - (tested with version 2.2.7)
* [CheckM](https://github.com/Ecogenomics/CheckM) - (tested with version 1.1.2)


# Install dependencies
Most of the tools's binary are provided, however [MaxBin](https://sourceforge.net/projects/maxbin2/files/) and [CheckM](https://github.com/Ecogenomics/CheckM) needed to be installed by user. After installation, a symbolic link with name OPERA-MS/tools_opera_ms/maxbin should be created and it is point to user installed MaxBin folder. A OPERA-MS/tools_opera_ms/checkm symbolic link should also be created for bin-evaluation method.

**Create an OPERA-MS conda environment**
```
conda create -n opera-ms python=3.6
```

**MaxBin2 installation guide using conda**
```
conda install -c bioconda maxbin2
ln -s /path_to/anaconda3/envs/opera-ms/opt/MaxBin-x.x.x/ OPERA-MS/tools_opera_ms/maxbin
```
Finally the maxbin2 "setting" file should be updated as described [here](https://sourceforge.net/projects/maxbin2/files/).

**CheckM installation guide using conda**
```
conda install -c bioconda checkm-genome
ln -s /path_to/anaconda3/envs/opera-ms/bin/checkm OPERA-MS/tools_opera_ms/
```
Lastly, **checkm data setRoot** should be setup as explain [here](https://github.com/Ecogenomics/CheckM/wiki/Installation#how-to-install-checkm).

**Python requirements**

* pip install pandas==1.0.3
* pip install scikit-learn==0.22.2<br><br>
