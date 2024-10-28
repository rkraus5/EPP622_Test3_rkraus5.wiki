Welcome to the EPP622_Test3_rkraus5 wiki!

This is the documentation for Option 1 of Test 3: assembling nanopore reads. 

# 1. Set Up
Navigate to the Test 3 Analysis folder and make a personal directory for your work:
```
cd /lustre/isaac/proj/UTK0318/test3/analysis
mkdir rkraus5
cd rkraus5
```
# 2. FastQC
First, we will run `fastqc` to get some basic info about the nanopore reads, including the number of input reads we will be assembling.

Make a new directory for the `fastqc` analysis and symbolically link the raw nanopore data:
```
mkdir 1_fastqc
cd 1_fastqc
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq .
```
Write a script for the analysis named `fastqc.sh`:
```
#!/bin/bash
#SBATCH -J fastqc
#SBATCH -A ISAAC-UTK0318
#SBATCH --nodes=1
#SBATCH --cpus-per-task=4
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-user=rkraus5@vols.utk.edu
#SBATCH --mail-type=ALL

module load fastqc

fastqc -t 4 microcitrus_australasica_nanopore.4.fastq
```
Then, run the script with `sbatch fastqc.sh`.

In a new terminal, copy the resulting .html files to your personal computer for inspection:
```
scp rkraus5@login.isaac.tennessee.edu:/lustre/isaac/proj/UTK0318/test3/analysis/rkraus5/1_fastqc/\*html .
```

# 3. Genome Assembly with `flye`:
This step will use `flye` to assemble the *Microcitrus australasica* genome from raw nanopore reads.

Make a new directory for the `flye` assembly analysis and symbolically link the raw data:
```
mkdir 2_flye
cd 2_flye
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq .
```
Create a conda environment for `flye` and install the program:
```
conda create -n flye bioconda::flye
```
Write a script named `flye_assembly.sh` for the genome assembly:
```
#!/bin/bash
#SBATCH -J flye_assembly
#SBATCH -A ISAAC-UTK0318
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=100G
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-user=rkraus5@vols.utk.edu
#SBATCH --mail-type=ALL

eval "$(conda shell.bash hook)"
conda activate flye

flye --nano-raw microcitrus_australasica_nanopore.4.fastq \
--out-dir ./flye_output \
--threads 16
```
Run the script with `sbatch flye_assembly.sh`.

# 3. Assembly Statistics with BBMap
This step will run BBMap's `stats.sh` tool to get summary statistics for the nanopore genome assembly.

Create a new directory and symbolically link the `.fasta` output file from the `flye` analysis:
```
mkdir 3_bbmap
cd 3_bbmap
ln -s /lustre/isaac/proj/UTK0318/test3/analysis/rkraus5/2_flye/flye_output/assembly.fasta .
```

Create a new environment and install BBMap:
```
conda create -n bbmap bioconda::bbmap
```

Write a script for the BBMap stats analysis:
```
#!/bin/bash
#SBATCH -J bbmap
#SBATCH -A ISAAC-UTK0318
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-user=rkraus5@vols.utk.edu
#SBATCH --mail-type=ALL

eval "$(conda shell.bash hook)"
conda activate bbmap

stats.sh in=assembly.fasta > assembly.stats
```
Run the script with `sbatch bbmap.sh` and then look at the stats with `nano assembly.stats`.

# 4. Compleasm
Finally, we will use `compleasm` to evaluate the genome assembly based on the presence of single-copy orthologs.

First, create a new directory for this analysis and symbolically link the `.fasta` output file from the genome assembly:
```
mkdir 4_compleasm
cd 4_compleasm
ln -s /lustre/isaac/proj/UTK0318/test3/analysis/rkraus5/2_flye/flye_output/assembly.fasta
```

Create a new environment and install compleasm:
```
conda create -n compleasm bioconda::compleasm
```
Write a script named `compleasm.sh`:
```
#!/bin/bash
#SBATCH -J compleasm
#SBATCH -A ISAAC-UTK0318
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-user=rkraus5@vols.utk.edu
#SBATCH --mail-type=ALL

eval "$(conda shell.bash hook)"
conda activate compleasm
compleasm download viridiplantae
compleasm \
run \
-a assembly.fasta \
-o assembly.compleasm \
-t 10 \
-l viridiplantae
```
Run the script with `sbatch compleasm.sh`.