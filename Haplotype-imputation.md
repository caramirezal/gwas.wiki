# Haplotype imputation


You may find a tutorial of shapeit2 implementation [here](https://mathgen.stats.ox.ac.uk/genetics_software/shapeit/shapeit.html#gettingstarted).

## 1. Getting shapeit2

Download shapeit from the developers repository [here](http://mathgen.stats.ox.ac.uk/genetics_software/shapeit/shapeit.html).

```
wget https://mathgen.stats.ox.ac.uk/genetics_software/shapeit/shapeit.v2.r904.glibcv2.12.linux.tar.gz
```

Untar the tar file, shapeit executable file es stored in the 'bin/' path. 


## 2. Running imputation
```
## Set the PATH
export PATH=$PATH:shapeit2/bin

## Running shapeit
shapeit -B shapeit2/example/gwas -M shapeit2/example/genetic_map.txt -O exam --thread 5
```

Genetic maps can be downloaded [here](https://www.biostat.wisc.edu/~kbroman/publications/mfdmaps/).