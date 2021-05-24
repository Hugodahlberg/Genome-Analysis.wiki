### Method
For the differential expression analysis I used the R package DESeq2. It estimates the variance-mean dependence in the counted reads against gene features in different conditions. In my case the conditions are _Leptospirillum ferriphilum_ growing in continuous cultures (with Fe2+) and _L. ferriphilum_ growing in bioleaching cultures (containing chalcopyrite). The input are the read count files (from htseq) labeled with the growing condition. The output are an MA-plot and, with the use of the R package ReportingTools, an html-report showing every gene feature with the log fold change and p-value.  

### Result and discussion

The MA plot can be seen below, every dot represents a CDS. 

![](https://github.com/Hugodahlberg/Genome-Analysis/blob/main/images/ma_plot.png)

The x-axis show the mean number of reads that were mapped to the feature and the y-axis determine log fold change (logFC) of the number of reads that were found in the two different growing condition, where positive logFC means that the CDS is more expressed in continous conditions than the batch condition and vice versa if logFC is negative. The blue color of the dots indicate that the logFC is statistically significant and the grey indicates that the logFC is not statistically significant. From the plot it is possible to see that a lot of genes are expressed and many of them show a statistically significant difference in expression between the two conditions. Meaning that the gene expression is quite different between the two growing conditions. However, in this plot it is not possible to see which CDS every dot corresponds to. 

In order to see which genes that are differentially expressed I created an [html-report](https://github.com/Hugodahlberg/Genome-Analysis/blob/main/genome_analysis_project/analysis/10_DESeq2/DiffExp_analysis_with_DESeq2_gene_name.html). The most interesting from the report can be seen in table 1 and 2.

Table 1. The table shows the 23* mostly differentially expressed CDS product where the batch growing condition expresses the CDS more than the continous growing condition. 
![logFC top batch](https://github.com/Hugodahlberg/Genome-Analysis/blob/main/images/logFC_top_batch.png)

Table 2. The table shows the 23* mostly differentially expressed CDS product where the continous growing condition expresses the CDS more than the batch growing condition. 
![logFC top continous](https://github.com/Hugodahlberg/Genome-Analysis/blob/main/images/logFC_top_cont.png)



*Since I got a lot of hypothetical proteins in my assembly and there was a lot of them that were in the top of mostly differentially expressed. I did the analysis again but without the hypothetical proteins to more easily get a more biologically interpretation of my results. 