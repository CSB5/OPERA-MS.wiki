# Introduction
A helper tool is presented to help users to perform essential metagenomic analysis conveniently. This tool can be used after OPERA-MS assembly to identify bins, quality of bins, read classification and identification of novel species.

In **OPERA-MS** v1.0 the following methods are included, binner, read concordance, bins evaluation, novel species analysis and data base creation (for read concordance and novel species analysis).

# Installation
After cloning the repository, most of the tools required should be functional, a way to check is to execute the following command.
```
python OPERA-MS-UTILS.py check-dependency
```
If one tool is not functional, please refer to the [**dependency installation guide**](#dependency-installation-guide).

To use the [**read-concordance**](#read-concordance) and [**novel-species**](#novel-species) tools, it is required to download tool specific database using the following commands:
```
# read-concordance analysis database
python OPERA-MS-UTILS.py utils-db --dbtype read-concordance

# novel-species analysis database
python ../OPERA-MS-UTILS.py utils-db --dbtype novel-species
```

# Usage

All the **OPERA-MS-UTILS** commands are using the config file **out_dir/opera-ms-utils.config** which is automatically generated during the **OPERA-MS** assembly. Refer to [Configuration file](https://github.com/CSB5/OPERA-MS/wiki/Configuration-file) for a complete description of that file.
To test **OPERA-MS-UTILS** commands on the **OPERA-MS** test file, simply use the following commands: 
```
cd  test_files

# read-concordance analysis
python ../OPERA-MS-UTILS.py read-concordance \
                            --config RESULTS/opera-ms-utils.config

# bin-evalutation analysis
python ../OPERA-MS-UTILS.py bin-evaluation \
                            --config RESULTS/opera-ms-utils.config \
                            --binner opera_ms_clusters

#novel-species identification analysis
python ../OPERA-MS-UTILS.py novel-species \
                            RESULTS/opera-ms-utils.config \
                            --out novel_species \
                            --binner opera_ms_clusters
```
Notice that we do not provide a test for the **binning** command as the short-read coverage of the **test_files** dataset is too low for **metabat2** and **maxbin2** to obtain meaningful results.

# OPERA-MS-UTILS commands

## opera-ms-db
Creation of custom genome database used during the **OPERA-MS** reference based clustering. The generation process requires a  directory containing all the database genome files, and a file indicating the genome file names (as in the directory) and their taxonomy (only species level is required). As an example, you can find the (taxonomy file)[] used to generate the **OPERA-MS** default database from the [GTDB representative genomes](https://data.ace.uq.edu.au/public/gtdb/data/releases/release89/89.0/gtdb_r89_rep_genomes.tar.gz).

__Usage__
```
python OPERA-MS-UTILS.py opera-ms-db \
                         --genomes-dir <genomes> \
                         --taxonomy <taxonomy.txt> \
                         --db-name <DB>
```
__Parameters__
```
-g, --genomes-dir:    Directory that contains genome files
-x, --taxonomy:       Species name of each genomes
-d, --db-name:        Database name
-t, --threads:        Number of threads [Default 2]
```

## read-concordance
This QC tools computes the correlation of the long and short-read genus/species abundance profiles. Abundance profiles are computed using [**kraken2**](https://github.com/DerrickWood/kraken2).

__Usage__
```
python OPERA-MS-UTILS.py read-concordance --config <config file>
```
__Parameters__
```
-c, --config:                 OPERA-MS-UTILS config file
-t, --thread:                 Number of threads [default value in config file]
-a, --abundance-threshold:    Abundance threshold at which a taxa is considered present [default 0.1]
```
__Output__<br>
The output will will be located in **out_dir/read-concordance/** and will contain the following files:
* **correlation_value.txt**: provides Pearson correlation at species and genus level 
* **S_abundance_comparison.txt** species and **G_abundance_comparison.txt** genus level abundance profiles for both technologies

## binning
Streamline binning of OPERA-MS assembled contigs using [MetaBAT2](https://bitbucket.org/berkeleylab/metabat/src/master/) or [MaxBin2](https://sourceforge.net/projects/maxbin2/files/).

__Usage__
```
python OPERA-MS-UTILS.py binning --config <config file>
```
__Parameters__
```
-c, --config:         OPERA-MS config file
-t, --thread:         Number of threads [default value in config file]
-b, --binner:         Binning method [default: MetaBat2] {metabat2, maxbin2}
-s, --sample-name:    Sample name [default: OPERA-MS output folder]
```
__Output__<br>
Bins are located in **out_dir/binner{metabat,maxbin2}/all**.

## bin-evaluation
Streamline bin evaluation using [**CheckM**](https://github.com/Ecogenomics/CheckM).

__Usage__
```
python OPERA-MS-UTILS.py bin-evaluation --config <config file>
```
__Parameters__
```
-c, --config:              folder containing bins (file extension .fasta)
-t, --thread:              Number of threads [default value in config file]
-b, --binner:              Bins for evaluation [default: metabat2] {metabat2, maxbin2, opera_ms_clusters}
-H, --high-qual-mags:      Completeness and contamination values for high quality bins [default: 90,5]
-M, --medium-qual-mags:    Completeness and contamination values for medium quality bins [default: 50,10]
```
__Output__:<br>
The output will be located in **out_dir/binner{metabat2, maxbin2, opera_ms_clusters}/** and will contains:
* the **high_quality** and **medium_quality** directories with that include high and medium quality bins respectively
* **bin_info.txt** that indicates the bin quality (HIGH, MEDIUM, LOW) and various bin assembly features (e.g. completeness, N50, N90, ...)

## novel-species
Identification of MAGs most closely related species and identification of novel species MAGs by comparison with representative genomes from [GTDB](https://gtdb.ecogenomic.org/) v89.0 and representatives MAGs from [Pasolli et al](https://www.sciencedirect.com/science/article/pii/S0092867419300017) and [Almeida et al](https://www.nature.com/articles/s41586-019-0965-1).

The procedure follow the one describe in [Chng et al.](https://www.nature.com/articles/s41591-020-0894-4). In summary, each MAGs is compared with the reference genome/MAGs with the [**Mash**](https://github.com/marbl/Mash) distance. MAGs with a closet genome/MAG with mash distance > 0.05 are considered novel. Finally novel MAGs are hierarchically clustered (single linkage with **Mash** distance) to identify species-level clusters at distance 0.05.<br>
The analysis must be executed after the **binning** and **bin-evaluation** commands.

__Usage__
```
python OPERA-MS-UTILS.py novel-species <config file(s)> --out <outdir>
```
__Parameters__
```
-o, --out:                  Output directory
-b, --binner:               Bin used for the analysis [default: metabat2] {metabat2, maxbin2, opera_ms_clusters}
-q, --mags-qual:            Quality of the MAGs used [default: high] {medium, high}
-c, --cluster-threshold:    Distance at which the genome will be clustered in the same species [default: 0.05]
-t, --threads:              Number of threads [default: 2]
```
__Output__:<br>
**out_path/MAGs_info.txt** sample output:

|ID|Status| Completness| Contamination|Size|#_contigs|Contig_N50|Longest_contig|Closest tax species|Closest tax genome|Distance to closest tax genome|Closest genome|Distance to closest genome|Novel status|Novel species ID|
|:---:|:---:|:---: |:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| sample1_bin.80 | HIGH | 100.0 | 0.81 | 2200888 | 2  | 1968356 | 1968356 | Collinsella_aerofaciens_E | GCF_001404695.1_genomic.fna.gz | 0.052117   | UMGS1597.fa.gz                            | 0.0370023  | KNOWN | NA |
| sample1_bin.8  | HIGH | 99.28 | 0.96 | 2184860 | 12 | 275744  | 473603  | Alistipes_putredinis      | GCF_000154465.1_genomic.fna.gz | 0.00645455 | 2318_XieH_2016__YSZC12003_35654__bin.7.fa | 0.0219276  | KNOWN | NA |
| sample2_bin.16 | HIGH | 99.33 | 0.69 | 2183735 | 21 | 240563  | 611603  | RUG013_sp001486445        | GCF_001486445.1_genomic.fna.gz | 0.0642645  | UMGS1293.fa.gz                            | 0.25242     | NOVEL | NS_135 |


# Dependencies
* python 3
  * [pandas](https://pandas.pydata.org/) (tested with version 1.0.3)
  * [scikit-learn](https://scikit-learn.org/stable/) (tested with version 0.22.2)
* [Mash](https://github.com/marbl/Mash) - (tested with version 2.2)
* [Kraken2](https://github.com/DerrickWood/kraken2) - (tested with version 2.0.7)
* [MetaBAT2](https://bitbucket.org/berkeleylab/metabat/src/master/) - (tested with version 2.12.1)
* [MaxBin2](https://sourceforge.net/projects/maxbin2/files/) - (tested with version 2.2.7)
* [CheckM](https://github.com/Ecogenomics/CheckM) - (tested with version 1.1.2)

# Dependency installation guide
Most of the tools's binaries are provided, however [MaxBin2](https://sourceforge.net/projects/maxbin2/files/) and [CheckM](https://github.com/Ecogenomics/CheckM) need to be installed manually. If you have already a local installation of the tool, you need to create a symbolic link with with the tool name (**maxbin** and/or **checkm**) in the **OPERA-MS/tools_opera_ms/** directory. If not, following the installation guide should provides the necessary commands and hints for an easy install of the dependencies.

<br>**Create an OPERA-MS conda environment**
```
conda create -n opera-ms python=3.6
```

<br>**MaxBin2 installation using conda**
```
conda install -c bioconda maxbin2
ln -s /path_to/anaconda3/envs/opera-ms/opt/MaxBin-x.x.x/ OPERA-MS/tools_opera_ms/maxbin
```
Finally the maxbin2 "setting" file should be updated as described [here](https://sourceforge.net/projects/maxbin2/files/).

<br>**CheckM installation using conda**
```
conda install -c bioconda checkm-genome
ln -s /path_to/anaconda3/envs/opera-ms/bin/checkm OPERA-MS/tools_opera_ms/
```
Lastly, **checkm data setRoot** should be setup as explain [here](https://github.com/Ecogenomics/CheckM/wiki/Installation#how-to-install-checkm).

<br>**Python libraries installation**
* pip install pandas==1.0.3
* pip install scikit-learn==0.22.2<br><br>
