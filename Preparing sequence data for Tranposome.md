**QUALITY TRIMMING**

All sequence data contain regions of low quality and it is strongly advised that the data be quality trimmed prior to analysis. There are many published methods for quality trimming, but I personally prefer [PRINSEQ](http://prinseq.sourceforge.net/). A standalone script for trimming can be downloaded from that page and this makes it easy to trim many files in parallel on a computer cluster.

**LENGTH TRIMMING**

The PRINSEQ tool will allow you to specify a lower length threshold when trimming. It is a good idea to remove very short sequences, e.g. less than 50 bp, because these short reads will produce lower confidence connections. Also, having sequences that are very short may produce warnings from BLAST (if the sequence is smaller than the word size).

**CONTAMINANT REMOVAL**

Another issue with WGS data is that the read set will typically be comprised of non-target sequences such as those derived from organelles. Also, many genomes have a high proportion of ribosomal DNA and simple repeats. It is advised that all of these sequences be removed to reduce the artifacts in the analysis, and to also reduce the computational resources required to run the analysis (e.g., leaving ribosomal DNA reads in the analysis is okay, but it will lead to much larger file sizes and greater memory usage).