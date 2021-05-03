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
Wrote the script for bwa and it took some time. 16:50 send it in as a batchjob, allocated 10h. The difficult part was to fix the for-loop since I had to separate and then pair the trimmed reads pairs file. With dicussion and help from the group I managed to specify the prefix of each file and then make a for-loop going through all of one copy of the pair and thereafter use the prefix of the file that is iterated over to pair it with its pair and put it in the bwa mem - command. With the bwa mem command I create a SAM file for all paired reads. They are then sorted and converted into a BAM file before it is copied to my analysis/08_bwa - directory, hopefully it will not take up too much space. If all goes well I will be using htSEQ next time and count the reads mapped to different genomic features, using the sorted BAM files from today and the gff file from earlier. 

### LAB 7, 29/4
Wrote the script for htseq and it was kind of complicated. First I removed the nucleotide sequence from the gff-file, using grep -n and head -n. I then searched for the metadata on ncbi to see which accesion numbers corresponds to which culture method. This was first done because I thought that I would run all bam-files from one of the culture method together which would result in a count of reads for all of the samples from one culture method in the same result.txt. However, in the end of the lab session I was adviced to run the htseq-command with one bam-file at a time generating 10 different result.txt-files. The reason for this was to easier follow a tutorial on the DiffExp-analysis that a TA linked. Therefore one batchjob for each sample was made. At first I failed with the jobs because I didn't have any index files for my sorted bam-files. So I changed the script so it would generate a bai-file as a first command. The htseq-command had a lot of important flags to include, such as -t, -i, -r and -f. I also included -s and -n. The last thing I did for the day was to send in my batchjobs. However, one of the jobs failed directly saying that "failed to open file". Will need to look into that next time. 

### LAB 8, 3/5
The job that failed last time was because there was no data in that file. So I did the bwa for that file again and then rerun the htseq script for the file. It turned out good. The rest of the lab I worked with deseq. Manage to figure it out to some degree, but will need to work some more with it next time to gain more insight into the differential expression analysis. 