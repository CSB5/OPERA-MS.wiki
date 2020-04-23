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
> python OPERA-MS-utils.py binner --config <config file>
```
_Required parameters_:
* -c, --config: folder containing bins (FASTA format)

_Optional parameters_:
* -m, --method: Number of threads
* -t, --threads: Number of threads



# Checkm
```
> python OPERA-MS-utils.py checkm --config <config file>
```
_Required parameters_:
* -c, --config: folder containing bins (FASTA format)

_Optional parameters_:
* -m, --method: Number of threads
* -t, --threads: Number of threads

# Kraken2
> python OPERA-MS-utils.py kraken2 --config <config file>
```
_Required parameters_:
* -c, --config: folder containing bins (FASTA format)

_Optional parameters_:
* -t, --threads: Number of threads

# Novel-analysis
> python OPERA-MS-utils.py kraken2 --config <config file>
```
_Required parameters_:
* -c, --config: folder containing bins (FASTA format)

_Optional parameters_:
* -t, --threads: Number of threads

# utils-db
> python OPERA-MS-utils.py kraken2 --config <config file>
```
_Required parameters_:
* -c, --config: folder containing bins (FASTA format)

_Optional parameters_:
* -t, --threads: Number of threads

# OPERA-MS-db
> python OPERA-MS-utils.py kraken2 --config <config file>
```
_Required parameters_:
* -c, --config: folder containing bins (FASTA format)

_Optional parameters_:
* -t, --threads: Number of threads

# Check installation
> python OPERA-MS-utils.py kraken2 --config <config file>
```
_Required parameters_:
* -c, --config: folder containing bins (FASTA format)

_Optional parameters_:
* -t, --threads: Number of threads