### Method 
For the synteny comparison, BLAST and Artemis Comparison Tool (ACT) was used. BLAST is a local alignment search tool so it was used to align my assembly to a closely related genome which in my case was _Leptospirillum ferrooxidans_. ACT was then used to visualize the alignment. 

### Result and discussion

The ACT visualization of the alignment can be seen below.
![](https://github.com/Hugodahlberg/Genome-Analysis/blob/main/images/ACT_result_edited.png)
The sequence of my assembly is in the top of the image and the sequence of _Leptospirillum ferrooxidans_ is in the bottom. Red lines indicate an alignment and blue lines indicates alignment on the reverse strand. The different colored ovals are to more easily group the different aligned segments. 

At first glance of the comparison it looks like there are a lot of translocations between the two genomes. However, one needs to remember from the assembly evalutation that my assembly is shifted so the first nucleotide of my assembly is not the start of the origin of replication. But that is the case for the _Leptospirillum ferrooxidans_ genome. From my gff-file I can see that the "cell division coordinator CPoB"-gene is at bp 850386 to 851201 and the "Chromosomal replication initiator protein DnaA"-gene is at bp 857552 to 858604 in my genome, which is the equivalence of the origin of replication. This could also be seen in the ACT visualization, where the first blue line from the _L. ferroxidans_ (green oval) goes to around bp 850000 in my assembly (green oval). This means that my assembly should be shifted around 850000 bp  to really align with the _L. ferroxidans_ genome. With that in mind it is possible to see a big inversion between the two genomes that spans from around bp 525000 to bp 1300000 (green and orange oval) in my genome. 

