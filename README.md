# The Metagenome of Black Band Disease

Metagenome analysis of a black band disease (BBD) coral community, made for MB5370 Marine Genomics at James Cook University. Long reads were assembled and binned into genomes, which were then classified and screened for photosynthesis and tetrathionate reduction pathways.

**Report:** https://rituk3009.github.io/bbd-metagenome/

## Contents

- `index.Rmd` and `index.html`: the report and its rendered version
- Workshop files: one for each stage of the analysis, which the report combines:
  - **assembly** of long reads with Flye
  - **binning** contigs into genomes with MetaBAT2
  - **bin quality** checks with CheckM
  - **taxonomic classification** with GTDB-Tk
  - **gene annotation** with Prokka
  - **pathway screening** for photosynthesis and tetrathionate reduction with MinPath

## Main result

The assembly was fragmented (7,955 contigs, N50 13 kb), but two bins were over 97% complete. One was *Roseofilum reptotaenium_A*, the only bin with all four photosynthesis enzyme families.

Author: Ritu Krishna Raju
