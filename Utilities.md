# Introduction
OPERA-MS in-cooperate a helper tool that allows user to use multiple metagenomic analysis tools conveniently. This tool can be used after performed OPERA-MS assembly to identify bins, quality of bins, read classification and identification of novel species.

In OPERA-MS version 1.0, binner, kraken2, Checkm, novel species analysis and data base creation.

# Dependency
* python 3
  * pandas v
  * scikit-learn
* Checkm

# Install dependencies
* pip install pandas
* pip install scikit-learn 

# Binner:
```
> python OPERA-MS-utils.py binner --method <binning method> --config <config file>
```
_Required parameters_:
* bin_folder: folder containing bins (FASTA format)
* out_folder: folder to write output files

_Optional parameters_:
* -t, --reduced_tree: Number of threads



# Checkm
xx

# Kraken2
xx

# Novel-analysis
xx

# utils-db
xx

# OPERA-MS-db
xx

# Check installation
xx