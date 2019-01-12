# Thursday 29.11.2018
- Reading the article of William Stafford Noble on organisation (https://doi.org/10.1371/journal.pcbi.1000424)
- Reading article the data was used for (https://genome.cshlp.org/content/24/11/1797)
- Preparing for the seminar presentation
- Reading useful links about RNA-seq analysis (https://rnaseq.uoregon.edu/#library-prep-overview) and  (http://sfg.stanford.edu/quality.html) Potentially useful as well: (https://galaxyproject.github.io/training-material/topics/introduction/tutorials/galaxy-intro-ngs-data-managment/tutorial.html)

# Monday 03.12.2018
- We had a meeting today where we started to do Quality control. 
- We made a short term plan for what we need to accomplish before the end of this week;
    * Quality control (read trimming, adapter removal and demultiplexing)
    * Alignment to mouse reference with TopHat (reference: MGSCv37/mm9/NCBIv37)
- The plan was written in more detail in the google doc, and contineously updated; https://docs.google.com/document/d/1ApCv7XCRPmc-aY-st0ezJGirbiAhBAcQxG0CMi3VzXc/edit?usp=sharing
- We uploaded the files to Uppmax by use of wget command
- path to files: <br>
```cd /proj/uppstore2018202/private/Mouse_organ_development/```

# Wednesday 05.12.2018
- We had a new meeting today to talk about our progress
- After looking at the results we got from the FastQC program, we came to the conclusion that 
  * Demultiplexing was not necessary, because they used Illumina TrueSeq kit. This kit incorporates an index that is sequenced as a separate read for each flow cell cluster, which may be used by the sequencing software to demultiplex reads before delivery to the end user (source, https://rnaseq.uoregon.edu/#analysis-demultiplexing)
  * There was no significant amount of adapters in our data.
  * After studying the Per Base Sequence Quality graphs, we came to the conclusion that overall base quality of all the samples was very good. End of read quality with a median of phred score above 20 is considered to be a good score(Ewing and Green, 1998). 

<img src="https://raw.githubusercontent.com/vildeka/Mouse-organ-development/master/Quality%20controll%20E15.png" />
As seen from the pictures, there is only in the second biological replicate for E 15.5 sample you can see that inter-quartile range move into the red area, meaning a quality score below 20. Still, the median and mean quality (red and blue line respectively) stay within the orange area. Based on this we decided to not trim any of the reads also considering recent papers debating the impact of trimming RNAseq reads. The authors found that quality trimming of RNA-Seq reads results in skewed gene expression estimates for up to 10% of genes (Williams et al.2016)
<img src="https://raw.githubusercontent.com/vildeka/Mouse-organ-development/master/Quality_controll_P29.png" />

**Scources:** <br> 
Ewing, B. and Green, P. (1998) ‘Base-calling of automated sequencer traces using phred. II. Error probabilities.’, Genome research. Cold Spring Harbor Laboratory Press, 8(3), pp. 186–94. doi: 10.1101/GR.8.3.186.

Williams, C. R. et al. (2016) ‘Trimming of sequence reads alters RNA-Seq gene expression estimates’, BMC Bioinformatics. BioMed Central, 17(1), p. 103. doi: 10.1186/s12859-016-0956-2.

# Thursday 06.12.2018
- We had a new meeting again today.
- Fernando had received an answer from our supervisor Siddharta about the question of trimming the reads. He said we should trim the read from around base 67, for the replicates of sample 52.
- We decided to split up the work.
  * Fernando: QC mainly trimming the reads
  * Sharmistaa: HISAT2 for mapping 
  * Me: HTSeq for read counting
  * Kajetan: DESeq for differential expression 
- Then we are only missing the last step of geneset enrichment
- I think we have managed to do a lot in a short time.

**HTSeq**
- I have downloaded the HTSeq files from this site: https://pypi.org/project/HTSeq/#files
- I downloaded the GFF reference file for mouse genome from NCBI version 37.2
- The file is located:<br>
``` cd /proj/uppstore2018202/private/Mouse_organ_development/HTSeq/```

# Thursday 20.12.2018
- I tried running the HTSeq count script today. To be able to do so I first had to convert the SAM files to BAM files by use of samtools 

```
module load  bioinfo-tools
module load samtools
samtools view -h ERR435952_2_aligned_reads.bam ERR435952_2_aligned_reads.sam
```

- To run the ount script I used the command:
```
python -m HTSeq.scripts.count ERR435952_2_aligned_reads.sam ./Mus_musculus/NCBI/build37.2/Annotation/Genes/genes.gtf
```

- However, when running the script I get an error message saying that some of the lines have missing information in the annotation file. 
- by removing the line that has missing values I could get the script to run until the next line with missing values came up. There were too many lines with missing values for this to work. 

# Sunday 06.01.2019
- I downloaded another version of the mouse annotation genome. I got the same error for this too. I tried again with a third version, same problem. Finally, I downloaded a version that seemed to work.
The files downloaded:<br> 
Mus_musculus_NCBI_build37.2.tar.gz <br> 
Mus_musculus.GRCm38.94.gtf <br> 
Mus_musculus.GRCm38.94.gff3 <br> 
GCA_000001635.8_GRCm38.p6_genomic.gff <br> 

- However, it turns out the output was missing the count values saying that every gene had 0 counts. 
Part of output:
```
ENSMUSG00000117336      0
ENSMUSG00000117337      0
ENSMUSG00000117338      0
ENSMUSG00000117340      0
ENSMUSG00000117341      0
__no_feature    23956233
__ambiguous     0
__too_low_aQual 533733
__not_aligned   1131205
__alignment_not_unique  16825420
```
- Because the poster needed to be finished by 9th of January we decided to not spend more time trying to solve the problem with HTSeq and instead move on by using the count data that was available from our supervisor. We still had to do the DESeq differential expression analysis and Gene enrichment analysis as well as visualization of the two. 

# Wednesday 08.01.2019
- Based on discussions in the group chat, I created a common PowerPoint document with a design suggestion. I used a colour pallet from a website with different colour pallet suggestions. 