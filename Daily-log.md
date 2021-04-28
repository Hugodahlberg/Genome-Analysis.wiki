### Lab 2, 9/4
Started with the DNA assembly. Started running canu, should be finished in the afternoon/evening. 
Started describing the assembly method in the wiki page.


### Lab 3, 14/4
Today I ran both quast and mummerplot. The assembly looks good.

### LAB 4, 20/4
Today I blasted my contig to Leptospirillum ferrooxidans C2-3 DNA, complete genome, and looked at the synteny. I also started checking the fastqc of the raw RNA reads and began trimming with trimmomatic.

### LAB 5, 23/4
Checked the trimmed RNA reads with fastqc, both my trimming and the TAs trimming. They looked similar to each other so we probably used similar trimming parameters. It also looked better than the raw reads which is nice. I then started working with the alignment of the RNA data, it will be a mess. Need to write some for-loop to align my paired read trimmed data but they are only soft links so don't know if it will work as I want it to do... Will see next time. 

### LAB 6, 28/4
Writing the script for bwa and it took some time. 16:50 send it in as a batchjob, allocated 10h. The difficult part was to fix the for-loop since I had to separate and then pair the trimmed reads pairs file. With dicussion and help from the group I managed to specify the prefix of each file and then make a for-loop going through all of one copy of the pair and thereafter use the prefix of the file that is iterated over to pair it with its pair and put it in the bwa mem - command. With the bwa mem command I create a SAM file for all paired reads. They are then sorted and converted into a BAM file before it is copied to my analysis/08_bwa - directory, hopefully it will not take up too much space. If all goes well I will be using htSEQ next time and count the reads mapped to different genomic features, using the sorted BAM file from today and the gff file from earlier. 