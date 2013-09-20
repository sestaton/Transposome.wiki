It is possible to run Tranposome with any read lengths, though it is necessary to modify the parameters for determining graph edges as the defaults are for Illumina data. For example, start by lowering the fraction coverage parameter in the configuration file. E.g., 

    blast_input:
      - sequence_file:     sunflower_500k_interleaved.fasta
      - sequence_num:      25_000
      - cpu:               2
      - thread:            12
      - output_directory:  sunflower_500k_transposome_PID90_COV55
    clustering_options:
      - in_memory:         1
      - percent_identity:  90
      - fraction_coverage: 0.55
      - merge_threshold:   100
    annotation_input:
      - repeat_database:  RepBase1801_sunflower_repeats.fasta
    annotation_options:
      - cluster_size:     500
      - blast_evalue:     10
    output:
