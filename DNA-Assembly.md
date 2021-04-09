# DNA Assembly

### Method

I am using canu for the DNA assembly as it was suggested in the student manual for my project with a prokaryotic genome and pacbio reads. It takes pacbio raw reads as an input and outputs contigs. A full Canu run includes three stages: correction (green), trimming (red), and assembly (purple). A more detailed description of the canu pipeline can be seen below.


![](https://github.com/Hugodahlberg/Genome-Analysis/blob/main/images/F1.large.jpg)

Canu stages share an interface for binary on-disk stores (databases) as well as parallel store construction. In all stages, the first step constructs an indexed store of input sequences, generates a k-mer histogram, constructs an indexed store of all-vs-all overlaps, and collates summary statistics. The correction stage (green) selects the best overlaps to use for correction, estimates corrected read lengths, and generates corrected reads. The trimming stage (red) identifies unsupported regions in the input and trims or splits reads to their longest supported range. The assembly stage (purple) makes a final pass to identify sequencing errors; constructs the best overlap graph; and outputs contigs, an assembly graph, and summary statistics.