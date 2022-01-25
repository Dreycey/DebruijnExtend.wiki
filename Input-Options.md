# Input Options

There are 3 different approaches to finding previously unforseen kmers: 
1. find closest using hamming distance [DEFAULT] 
2. find closest pre-clustered centroid using hamming distance (using '--use_clusters' with hamming threshold)
3. perform DebruijnExtend using smaller k values recursively (using `--recursive` flag)

# Download Defualt files
Use a tool, `gdown`, to retrieve the files. `gdown` is included in the conda file.
```
gdown --folder --id 1VJKvfBaNFQj0zXCwKDTKcBzkgRT26bz-
```


## General Usage
* General Usage
```
DebruijnExtend.py [-h] [-v] -i INPUT (protein fasta) \
                            -o OUTPUT_FILE (ss3 file) \
                            -ht HASH_TABLE \
                            [-c USE_CLUSTERS] \
                            [-d CSV_DATA_PATH] \
                            [-t THREADS]
```

The input fasta file may be a single protein or a multifasta. The ordering of the output file will have the same format with the predicted 3-state secondary structure appearing below the name of the protein.

## Using DefaultData (pulled using the above)
Before using the below methods, make sure to get the premade hash table and clusters using the gdown command ('Download Defualt files' section above)

### using default KNN (non-cluster method; time expensive)

EXAMPLE (kmer size=10,CT=6):                                                                        
```
python3 DebruijnExtend.py -i examples/gfp.fasta \
                          -o result.ss3 \
                          -ht DefaultData/prothashtable_10.p
```

### using default file with cluster-heuristic KNN (fast)
EXAMPLE:                                                                        
```
python3 DebruijnExtend.py -i examples/gfp.fasta \
                          -o result.ss3
                          -ht DefaultData/prothashtable_10.p \
                          -c DefaultData/cluster_file.pickle
```

## Creating new data files (hash table and clusters)

### Creating new hash table (with default CSV)
If the goal is to create a hash table of size 6, an integer can be supplied to the kmer flag `-ht 6`:
```
Python DebruijnExtend.py -i examples/gfp.fasta \
                         -o result.ss3 \
                         -ht 6
```

### Creating new hash table AND clusters (with default CSV)
If the goal is to create a hash table of size 6, an integer can be supplied to the kmer flag `-ht 6`:
```
Python DebruijnExtend.py -i examples/gfp.fasta \
                         -o result.ss3 \
                         -ht 6 \
                         --use_clusters 3
```
This creates a hash table of kmer size 6, if it doesn't exists. This hash table is then used to create the clusters with a hamming distance cut off of 3.

### Using recursive DebruijnExtend

```
python3 DebruijnExtend.py -i examples/gfp.fasta \
                         -o result.ss3 \
                         -ht 6 \
                         --recursive
```
Before running this command, you must have all kmer files below the specified k size. We recommend using the following first:
```
python3 DebruijnExtend.py -i examples/gfp.fasta -o result.ss3 -ht 3 --recursive;
python3 DebruijnExtend.py -i examples/gfp.fasta -o result.ss3 -ht 4 --recursive;
python3 DebruijnExtend.py -i examples/gfp.fasta -o result.ss3 -ht 5 --recursive;
python3 DebruijnExtend.py -i examples/gfp.fasta -o result.ss3 -ht 6 --recursive;
```
**note**: this would allow for using recursive for k size 6.

### Creating new hash table (with new CSV)
A new CSV for creating the hash table and clusters can be used, as long as a path is given:
```
Python DebruijnExtend.py -i examples/gfp.fasta \
                         -o result.ss3 \
                         -ht 10 \
                         -c 7 \
                         -d ${PWD}/NEW.csv 
```

**note**, any supplied CSV must follow the following format:
```
sequence length,PDB name,Protein Sequence,3 char ss3
50,'1PTQ','HRFKVYNYMSPTFCDHCGSLLWGLVKQGLKCEDCGMNVHHKCREKVANLC','CCEEEECCCCCCECCCCCCECCCCCCCEEEECCCCCEECHHHHCCCCCCC'
```