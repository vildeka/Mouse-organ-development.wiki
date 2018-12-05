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
- The plan was written in more detail in the google doc; https://docs.google.com/document/d/1ApCv7XCRPmc-aY-st0ezJGirbiAhBAcQxG0CMi3VzXc/edit?usp=sharing
- We uploaded the files to Uppmax by use of wget command

# Wednesday 05.12.2018
- We had a new meeting today to talk about our progress
- After looking at the results we got from the FastQC program, we came to the conclusion that 
  * Demultiplexing was not necessary, because they used Illumina TrueSeq kit. This kit incorporates an index that is sequenced as a separate read for each flow cell cluster, which may be used by the sequencing software to demultiplex reads before delivery to the end user (source, https://rnaseq.uoregon.edu/#analysis-demultiplexing)
  * There was no significant amount of adapters in our data.
  * After studying the Per Base Sequence Quality graphs, we came to the conclusion that overall base quality of all the samples was very good. End of read quality with a median of phred score above 20 is considered to be good (source:). 

<img src="https://raw.githubusercontent.com/vildeka/Mouse-organ-development/master/Quality%20controll%20E15.png" />
As seen from the pictures, there is only in the second E 15.5 sample you can see that inter-quartile range move into the red area, meaning a quality score below 20. Still the median and mean quality (read and blue line respectively) stay within the orange 
<img src="https://raw.githubusercontent.com/vildeka/Mouse-organ-development/master/Quality_controll_P29.png" />

