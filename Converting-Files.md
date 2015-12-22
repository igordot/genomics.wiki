Convert gene annotations from GTF to genePred refFlat format. Tested with Ensembl GTF file and used for Picard CollectRnaSeqMetrics.  
gtfToGenePred obtained from http://hgdownload.cse.ucsc.edu/admin/exe/
```
gtfToGenePred -genePredExt -geneNameAsName2 genes.gtf refFlat.tmp.txt
paste <(cut -f 12 refFlat.tmp.txt) <(cut -f 1-10 refFlat.tmp.txt) > refFlat.txt
gzip refFlat.txt
```

***

Convert SRA (Sequence Read Archives) files to FASTQs.  
NCBI SRA Toolkit obtained from http://eutils.ncbi.nih.gov/Traces/sra/?view=software
```
/path/sratoolkit.2.3.4/bin/fastq-dump -v --split-files --gzip file.sra
```
