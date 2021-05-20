# DNA Assembly

### Method

I am using canu for the DNA assembly as it was suggested in the student manual for my project with a prokaryotic genome and pacbio reads. It takes pacbio raw reads as an input and outputs contigs. A full Canu run includes three stages: correction (green), trimming (red), and assembly (purple). A more detailed description of the canu pipeline can be seen below.


![](https://github.com/Hugodahlberg/Genome-Analysis/blob/main/images/F1.large.jpg)

Canu stages share an interface for binary on-disk stores (databases) as well as parallel store construction. In all stages, the first step constructs an indexed store of input sequences, generates a k-mer histogram, constructs an indexed store of all-vs-all overlaps, and collates summary statistics. The correction stage (green) selects the best overlaps to use for correction, estimates corrected read lengths, and generates corrected reads. The trimming stage (red) identifies unsupported regions in the input and trims or splits reads to their longest supported range. The assembly stage (purple) makes a final pass to identify sequencing errors; constructs the best overlap graph; and outputs contigs, an assembly graph, and summary statistics.


### Result and evaluation
The most interesting output from the canu script is the contig-file (called "assembly.contigs.fasta"). To evaluate the contigs I used both quast and mummerplot. The evaluation shows that I have three different contigs, one that is ~2.3kbp, another that is ~44kbp, and the big one is ~2571kbp. The full report on the quast result can be found [here](https://github.com/Hugodahlberg/Genome-Analysis/blob/main/genome_analysis_project/analysis/02_quast/quast_results/results_2021_04_14_15_13_28/report.pdf). The length of my assembled contigs are quite similar to the length of the contigs reported by Christel _et. al_ (2017), which are ~2569kbp and ~41kbp. The similar contig-length are expected since the same reads are used. Why the length is not exactly the same can be explained by different assembly methods, I used canu and Christel _et. al_ used HGAP3. This could possibly also explain why I got one extra short contig, but since it is only ~2.3kbp I consider it as garbage anyway. The evaluation of the assembly using mummerplot can be seen below. 
![](https://github.com/Hugodahlberg/Genome-Analysis/blob/main/genome_analysis_project/analysis/03_mummer/mummer.png)

Although it is not a straight line from the bottom left corner to the top right corner one can see that my long contig is aligned to the reference genome, which is the genome that Christel _et. al_ assembled. Why the blue line looks like it does is because of the nature of prokaryotes genomes. A prokaryotes' genome is circular and therefore has not a constant starting point, this can be seen in the mummerplot where the line breaks. It reaches the bottom of the diagram before it reaches the right hand side, but the exact x-value where the line reaches the bottom of the diagram it continues from the top of the diagram. Meaning that the two sequences are the same but shifted some kbp between each other. Why the line goes from top left to bottom right instead of bottom left to top right is because the reference is aligned with the reverse strand of the contig. 

All in all, the assembly is similar to the one in the article so it looks good. 