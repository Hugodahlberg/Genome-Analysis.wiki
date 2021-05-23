### Method
For the differential expression analysis I used the R package DESeq2. It estimates the variance-mean dependence in the counted reads against gene features in different conditions. In my case the conditions are _Leptospirillum ferriphilum_ growing in continuous cultures (with Fe2+) and _L. ferriphilum_ growing in bioleaching cultures (containing chalcopyrite). The input are the read count files (from htseq) labeled with the growing condition. The output are an MA-plot and, with the use of the R package ReportingTools, an html-report showing every gene feature with the log fold change and p-value.  

### Result and discussion

The MA plot can be seen below, every dot represents a CDS. 

![](https://github.com/Hugodahlberg/Genome-Analysis/blob/main/images/ma_plot.png)

The x-axis show the mean number of reads that were mapped to the feature and the y-axis determine log fold change (logFC) of the number of reads that were found in the two different growing condition, where positive logFC means that the CDS is more expressed in continous conditions than the batch condition and vice versa if logFC is negative. The blue color of the dots indicate that the logFC is statistically significant and the grey indicates that the logFC is not statistically significant.

