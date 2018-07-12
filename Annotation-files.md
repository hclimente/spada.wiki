Annotation files contain all the information on genes and transcripts spada needs to work, from gene coordinates to isoform features and protein-protein interactions. We have pre-generated annotation files for some of the common annotations below. To use one, download it to your working directory, and add the corresponding flag in spada.

- [GENCODE v23](https://github.com/hclimente/spada/raw/master/annotation_files/gencode_v23.pklz), `--annotation gencode_v23.pklz`.

All the annotation files were generated on GRCh38 and [BioGRID](https://thebiogrid.org) version 153. Disordered regions were calculated using [IUPRED](https://www.ncbi.nlm.nih.gov/pubmed/15955779) and Pfam and ProSite features were retrieved from [ENSEMBL](https://ensembl.org).

## Creating your own annotation files

If the annotation file you need is not available above, you can generate them yourself via `spada init`. We provide a script at [`annotation_files/get_gencode_annotation.nf`](https://github.com/hclimente/spada/blob/master/annotation_files/get_gencode_annotation.nf) that vastly simplifies the process if using GENCODE/ENSEMBL annotation.