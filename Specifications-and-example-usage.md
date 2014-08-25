This guide describes the files and formats produced by Transposome. The naming convention for the output files is chosen by the user, and is taken from the configuration file. First, we will look at a configuration file and describe each field. Next, we will execute the program `transposome` provided the configuration we will use, and then we will take a look at each file generated. Here is an example configuration file:

    blast_input:
      - sequence_file:      SRR486236_trimmed_filteredall_100k_interl.fasta
      - sequence_num:       10000
      - cpu:                2
      - thread:             2
      - output_directory:   maize_transposome_results_out_100k_8-21
    clustering_options:
      - in_memory:          1
      - percent_identity:   90
      - fraction_coverage:  0.55
      - merge_threshold:    100
    annotation_input:
      - repeat_database:    maizeTEdb_23-Apr-2013_20-45_rfmt.fasta
    annotation_options:
      - cluster_size:       100
      - blast_evalue:       10
    output:
      - run_log_file:       maize_log_100k_8-21.txt
      - cluster_log_file:   maize_cluster_report_100k_8-21.txt

This file is in [YAML](http://en.wikipedia.org/wiki/YAML) format and has five sections: *blast_input*, *clustering_options*, *annotation_input*, *annotation_options*, and *output*. Each of these sections contains a list of key/value pairs which describe the options for part of the analysis or input/output files. Only the value (the right-hand field) should be modified. 

--------------------------------------------------------------------------------------------------------------

Here is a detailed description of this example configuration broken down by section:

*blast_input*
- sequence_file - (*string*) This is the sequence reads to be used for finding repeats. Typically, this data would be quality trimmed and contaminants (DNA from non-target species, organelles, etc.) would be removed.
- sequence_num - (*int*) This is the number of reads to be analyzed for similarity by each thread in the all vs. all BLAST step. It should be set to a number less than the number of reads, ideally something that is equally divisible by the number of reads and thread level so all CPUs are used. If running a serial analysis (i.e., 1 CPU and 1 thread) just leave this as the default value.
- cpu - (*int*) The number of CPUs to be used by each thread in the all vs. all BLAST step, and the number of CPUs that will be used during the annotation step.
- thread -  (*int*) The number of threads to use during the all vs. all BLAST step. *IMPORTANT:* the number of CPUs used will be `thread x cpu` so choose this number carefully. See the wiki entry on [setting the appropriate thread level](https://github.com/sestaton/Transposome/wiki/Choosing-the-appropriate-thread-level) for more information.

*clustering_options*
- in_memory - (*Bool* - 0/1) This specifies whether the method for finding pairs in the graph should perform all calculations in RAM vs. using an index on-disk. The options are 1 for yes, or 0 for no. This should almost always be left set to 1 unless computer memory limitations become an issue because the analysis is much faster when calculations are performed in-memory.
- percent_identity - (*int*) This specifies the percent match between two pairs required to keep a match. This option typically has little impact on the results, but in may be informative to vary this and compare the results from other parameter settings.
- fraction_coverage - (*float*) - The fraction of overlap between two reads required to keep a match. Similar to the percent_identity option, this usually has little impact on the results but it may be informative to vary this from the default of 0.55.
- merge_threshold - (*int*) The number of paired-end reads required to be split between two clusters in order for them to be merged. This should be set to a fraction to a small fraction of the total reads such as 0.0001 or 0.001. This option can often have a large impact on the clustering results and an evaluation of this parameter on the results in advised.

*annotation_input*
- repeat_database - (*string*) The FASTA file of sequences, typically transposable elements from a closely related species, to be used for annotation.

*annotation_options*
- cluster_size - (*int*) The minimum cluster size, in terms of read number, to be used for annotation. Setting this parameter to a larger value will result in faster run times, but fewer clusters being annotated, while setting this parameter to less than 100 has very little impact on the results.
- blast_evalue - (*double*) The expectation value cutoff used for the BLAST annotation step. This can be set to a smaller value to refine the results, but has little impact. The default of 10 is advised.

*output*
- run_log_file - (*string*) The file to log the progress and results of Transposome. It is advised to set this to something unique reflecting the date, species, and parameter set.
- cluster_log_file - (*string*) - This file will be used to store the clustering and annotation results. Note that all the annotation files will be generated from this file base name (Explained below). 

--------------------------------------------------------------------------------------------------------------

The input sequence file and the repeat database are assumed to be in the working directory in the above example. The full PATH to those files must be specified if they are not in the working directory. Here is how we would execute `transposome` with the above configuration (which we will call "transposome_maize.yml"):

```bash
#!/bin/bash

cd `pwd`

transposome --config transposome_maize.yml
```

We put this command in a Bash script (and call it "transposome.sh") so that it can be submitted to a queuing system, or executed at the command line. Here is how we would submit this to the queue (using SGE):

```bash
qsub -q queue -pe thread 4 transposome.sh
```

Note that "queue" would have to be a real queue name, and we specify 4 threads since we chose 2 CPUs X 2 threads in the configuration. When the process completes, which takes about 10 min. for 100k reads with maize, we should see our results in the output directory we specified in the configuration:

    $ ll maize_transposome_results_out_100k_8-21
    total 579684
    -rw-r--r-- 1 statonse jmblab     26680 Aug 21 17:15 maize_cluster_report_100k_8-5_annotations_summary.tsv
    -rw-r--r-- 1 statonse jmblab      6808 Aug 21 17:15 maize_cluster_report_100k_8-5_annotations.tsv
    -rw-r--r-- 1 statonse jmblab     22820 Aug 21 17:10 maize_cluster_report_100k_8-5_singletons_annotations_summary.tsv
    -rw-r--r-- 1 statonse jmblab   1160693 Aug 21 17:10 maize_cluster_report_100k_8-5_singletons_annotations.tsv
    -rw-r--r-- 1 statonse jmblab     39793 Aug 21 17:10 maize_cluster_report_100k_8-5.txt
    -rw-r--r-- 1 statonse jmblab      3615 Aug 21 17:15 maize_log_100k_8-5.txt
    -rw-r--r-- 1 statonse jmblab 399792759 Aug 21 16:54 SRR486236_trimmed_filteredall_100k_s56_interl_allvall_blast.bln
    drwx--x--x 2 statonse jmblab      4096 Aug 21 17:10 SRR486236_trimmed_filteredall_100k_s56_interl_allvall_blast_louvain_cls_fasta_files_08_21_2014_17_09_25
    drwx--x--x 2 statonse jmblab     12288 Aug 21 17:15 SRR486236_trimmed_filteredall_100k_s56_interl_allvall_blast_louvain_cls_fasta_files_08_21_2014_17_09_25_annotations
    -rw-r--r-- 1 statonse jmblab  61123811 Aug 21 17:08 SRR486236_trimmed_filteredall_100k_s56_interl_allvall_blast_louvain.cls.membership.txt
    -rw-r--r-- 1 statonse jmblab  93489414 Aug 21 16:57 SRR486236_trimmed_filteredall_100k_s56_interl_allvall_blast_louvain.hs
    -rw-r--r-- 1 statonse jmblab   1993723 Aug 21 16:56 SRR486236_trimmed_filteredall_100k_s56_interl_allvall_blast_louvain.idx
    -rw-r--r-- 1 statonse jmblab  34326599 Aug 21 16:57 SRR486236_trimmed_filteredall_100k_s56_interl_allvall_blast_louvain.int
    -rw-r--r-- 1 statonse jmblab   1553498 Aug 21 17:10 SRR486236_trimmed_filteredall_100k_s56_interl_allvall_blast_louvain_merged_08_21_2014_17_09_25.cls
    -rw-r--r-- 1 statonse jmblab      1365 Aug 21 17:02 SRR486236_trimmed_filteredall_100k_s56_interl_allvall_blast_louvain.tree.log