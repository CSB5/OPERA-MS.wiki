# Introduction
**OPERA-MS-UTILS** provides different utilities to customize **OPERA-MS** assembly, QC reads from different technologies and perform essential post-assembly metagenomic analysis conveniently:
* [**opera-ms-db**](#opera-ms-db): generate a custom database used in OPERA-MS's reference-based clustering
* [**read-concordance**](#read-concordance): compute abundance profile correlation between long and short-read sequencing data
* [**binning**](#binning): bin OPERA-MS contigs using [MetaBAT2](https://bitbucket.org/berkeleylab/metabat/src/master/) or [MaxBin2](https://sourceforge.net/projects/maxbin2/files/)
* [**bin-evaluation**](#bin-evaluation): assess bin quality with [CheckM](https://github.com/Ecogenomics/CheckM)
* [**novel-species**](#novel-species) analysis of **OPERA-MS** metagenome-assembled-genomes (MAGs) to identify closely related species and MAGs for novel species

# Installation
After cloning the repository, most of the tools should be functional. To identify which tools are functional/non-functional, and to know for which utility command they are required, you can use the following command:
```
python OPERA-MS-UTILS.py check-dependency
```
For non-functional tools, please refer to the [**dependency installation guide**](#dependency-installation-guide).

To use the [**read-concordance**](#read-concordance) and [**novel-species**](#novel-species) utilities, tool-specific databases need to be downloaded using the following commands:
```
# novel-species analysis database
python ../OPERA-MS-UTILS.py utils-db --dbtype novel-species

# read-concordance analysis database [kraken2 database]
python OPERA-MS-UTILS.py utils-db --dbtype read-concordance
```
Note that, if you already have a [Kraken2](https://github.com/DerrickWood/kraken2) database (a path containing `{hash,opts,taxo}.k2d` index files) you can instead create a symbolic link:
```
ln -s /path_to/kraken2/db/ OPERA-MS/utils_db/kraken_db
```

# Usage

All **OPERA-MS-UTILS** commands use a config file [**out_dir/opera-ms-utils.config**](https://github.com/CSB5/OPERA-MS/wiki/Configuration-file) which is automatically generated during **OPERA-MS** assembly.<br> 
To test **OPERA-MS-UTILS** on the **OPERA-MS** test file, simply use the following commands: 
```
cd  test_files

# read-concordance analysis
python ../OPERA-MS-UTILS.py read-concordance \
                            --config RESULTS_UTILS/opera-ms-utils.config

# bin-evalutation analysis
python ../OPERA-MS-UTILS.py bin-evaluation \
                            --config RESULTS_UTILS/opera-ms-utils.config \
                            --binner opera_ms_clusters

# novel-species identification analysis
python ../OPERA-MS-UTILS.py novel-species \
                            RESULTS_UTILS/opera-ms-utils.config \
                            --out novel_species \
                            --binner opera_ms_clusters
```
Notice, that we do not provide a test for the [**binning**](#binning) command as the short-read coverage of the **test_files** dataset is too low for [MetaBAT2](https://bitbucket.org/berkeleylab/metabat/src/master/) and [MaxBin2](https://sourceforge.net/projects/maxbin2/files/) to obtain meaningful results.

# OPERA-MS-UTILS commands

## opera-ms-db
Creation of custom genome database to be used during **OPERA-MS**'s reference-based clustering. The generation process requires a  directory containing all genome files, and a file indicating genome names and their taxonomy (only species level is required). As an example, you can find the [taxonomy file](https://ndownloader.figshare.com/files/23085146) used to generate **OPERA-MS**'s default database from [GTDB representative genomes](https://data.ace.uq.edu.au/public/gtdb/data/releases/release89/89.0/gtdb_r89_rep_genomes.tar.gz).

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
-x, --taxonomy:       Species-level taxonomy of genomes
-d, --db-name:        Database name
-t, --threads:        Number of threads [default: 2]
```

## read-concordance
This QC tool computes the correlation of long and short-read taxonomic profiles (genus/species-level). Taxonomic profiles are computed using [Kraken2](https://github.com/DerrickWood/kraken2).

__Usage__
```
python OPERA-MS-UTILS.py read-concordance --config <config file>
```
__Parameters__
```
-c, --config:                 OPERA-MS-UTILS config file
-a, --abundance-threshold:    Abundance threshold at which a taxa is considered present [default: 0.1]
-t, --thread:                 Number of threads [default: 2]
```
__Output__<br>
Output files can be found in **out_dir/read-concordance**:
* **correlation_value.txt**: Pearson correlation at species and genus level 
* **S_abundance_comparison.txt** species and **G_abundance_comparison.txt** genus level abundance profiles for short and long-read data

## binning
Streamlined binning of OPERA-MS assembled contigs using [MetaBAT2](https://bitbucket.org/berkeleylab/metabat/src/master/) or [MaxBin2](https://sourceforge.net/projects/maxbin2/files/).

__Usage__
```
python OPERA-MS-UTILS.py binning --config <config file>
```
__Parameters__
```
-c, --config:         OPERA-MS-UTILS config file
-b, --binner:         Binning method [default: MetaBat2] {metabat2, maxbin2}
-s, --sample-name:    Sample name [default: OPERA-MS output folder]
-t, --thread:         Number of threads [default: 2]
```
__Output__<br>
Bins are located in **out_dir/binner{metabat,maxbin2}/all**.

## bin-evaluation
Streamlined bin evaluation using [CheckM](https://github.com/Ecogenomics/CheckM).

__Usage__
```
python OPERA-MS-UTILS.py bin-evaluation --config <config file>
```
__Parameters__
```
-c, --config:              OPERA-MS-UTILS config file
-b, --binner:              Bins for evaluation [default: metabat2] {metabat2, maxbin2, opera_ms_clusters}
-H, --high-qual-mags:      Completeness and contamination thresholds for high quality bins [default: 90,5]
-M, --medium-qual-mags:    Completeness and contamination thresholds for medium quality bins [default: 50,10]
-t, --thread:              Number of threads [default: 2]
```
__Output__:<br>
Output files can be found in **out_dir/binner{metabat2, maxbin2, opera_ms_clusters}**:
* **high_quality** and **medium_quality** directories that include sequences for high and medium quality bins 
* **bin_info.txt** that indicates bin quality (HIGH, MEDIUM, LOW) and various assembly statistics (e.g. completeness, N50, N90)

## novel-species
Identification of closely related species to **OPERA-MS** MAGs and MAGs for novel species by comparison with representative genomes from [GTDB v89.0](https://gtdb.ecogenomic.org/) and representatives MAGs from [Pasolli et al](https://www.sciencedirect.com/science/article/pii/S0092867419300017) and [Almeida et al](https://www.nature.com/articles/s41586-019-0965-1). The procedure followed is the one described in [Chng et al](https://www.nature.com/articles/s41591-020-0894-4). Briefly, each **OPERA-MS** MAG is compared with reference genomes/MAGs using the [Mash](https://github.com/marbl/Mash) distance. **OPERA-MS** MAGs whose closet genome/MAG has mash distance >0.05 are considered as coming from novel species. Finally, novel MAGs are hierarchically clustered (single linkage with Mash distance) to identify species-level clusters at a threshold of 0.05.<br>
This analysis must be executed after the [**binning**](#binning) and [**bin-evaluation**](#bin-evaluation) commands.

__Usage__
```
python OPERA-MS-UTILS.py novel-species <config file(s)> --out <outdir>
```
__Parameters__
```
-o, --out:                  Output directory
-b, --binner:               Bins used for the analysis [default: metabat2] {metabat2, maxbin2, opera_ms_clusters}
-q, --mags-qual:            Quality of the MAGs used [default: high] {medium, high}
-c, --cluster-threshold:    Maximum distance at which 2 genomes are considered to be from the same species [default: 0.05]
-t, --threads:              Number of threads [default: 2]
```
__Output__:<br>
Analysis results are summarized in the [**out_path/MAGs_info.txt**](https://github.com/CSB5/OPERA-MS/wiki/MAG-info-file-description) file.<br><br>

# Dependencies
* python 3.6
  * [pandas](https://pandas.pydata.org/) (tested with version 1.0.3)
  * [scikit-learn](https://scikit-learn.org/stable/) (tested with version 0.22.2)
* [Mash](https://github.com/marbl/Mash) - (tested with version 2.2)
* [Kraken2](https://github.com/DerrickWood/kraken2) - (tested with version 2.0.7)
* [MetaBAT2](https://bitbucket.org/berkeleylab/metabat/src/master/) - (tested with version 2.12.1)
* [MaxBin2](https://sourceforge.net/projects/maxbin2/files/) - (tested with version 2.2.7)
* [CheckM](https://github.com/Ecogenomics/CheckM) - (tested with version 1.1.2)

# Dependency installation guide
Most of the tools have their binaries included, however [MaxBin2](https://sourceforge.net/projects/maxbin2/files/) and [CheckM](https://github.com/Ecogenomics/CheckM) need to be installed manually. If you have already a local installation of the tool, you can create a symbolic link with the tool name (**maxbin2** and/or **checkm**) in the **OPERA-MS/tools_opera_ms** directory to allow **OPERA-MS-UTILS** to use it. If not, the following installation guide should provide the necessary commands and hints for easy installation of these dependencies.

<br>**Create an OPERA-MS conda environment**
```
conda create -n opera-ms python=3.6
conda activate opera-ms
```

<br>**MaxBin2 installation using conda**
```
conda install -c bioconda maxbin2
ln -sf $(dirname $(readlink -f `which run_MaxBin.pl`)) tools_opera_ms/maxbin2
```
Finally the **maxbin2 "setting" file** should be updated as described [here](https://sourceforge.net/projects/maxbin2/files/).

<br>**CheckM installation using conda**
```
conda install -c bioconda checkm-genome
ln -sf $(readlink -f `which checkm`) tools_opera_ms/
```
Lastly, **checkm data setRoot** should be setup as explained [here](https://github.com/Ecogenomics/CheckM/wiki/Installation#how-to-install-checkm).

<br>**Python library installation**
```
pip install pandas==1.0.3
pip install scikit-learn==0.22.2
```