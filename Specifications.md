This guide describes the files and formats produced by Transposome. The naming convention for the output files is chosen by the user, and is taken from the configuration file. First, we will look at a configuration file and describe each field. Next, we will execute the program `transposome` provided the configuration we will use, and then we will take a look at each file generated. Here is an example configuration file:

    blast_input:
      - sequence_file:      SRR486236_trimmed_filteredall_100k_s56_interl.fasta
      - sequence_num:       10000
      - cpu:                2
      - thread:             2
      - output_directory:   maize_transposome_results_out_100k_s56_8-21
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

This file is in [YAML](http://en.wikipedia.org/wiki/YAML) and five sections: *blast_input*, *clustering_options*, *annotation_input*, *annotation_options*, and *output*. Each of these sections contains a list of key/value pairs which describe the options for part of the analysis or input/output files. Only the value (the right-hand field) should be modified. 

Here is a detailed description of this example configuration broken down by section:
*blast_input*
- sequence_file - This is the sequence reads to be used for finding repeats. Typically, this data would be quality trimmed and contaminants (DNA from non-target species, organelles, etc.) would be removed.
- sequence_num - This is the number of reads to be analyzed for similarity by each thread in the all vs. all BLAST steop. It should be set to a number less than the number of reads, ideally something that is equally divisible by the number of reads and thread level so all CPUs are used. If running a serial analysis (i.e., 1 CPU and 1 thread) just leave this as the default value.
- cpu - The number of CPUs to be used by each thread in the all vs. all BLAST step, and the number of CPUs that will be used during the annotation step.
- thread -  The number of threads to use during the all vs. all BLAST step. *IMPORTANT:* the number of CPUs used will be `thread x cpu` so choose this number carefully. See the wiki entry on [setting the appropriate thread level](https://github.com/sestaton/Transposome/wiki/Choosing-the-appropriate-thread-level) for more information.