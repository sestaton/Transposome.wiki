The use of the `transposome` is intended to be simple and fun, and there are no complicated options or arguments to learn. The only requirement is to edit the configuration file in the Transposome/config directory and pass this to the program `transposome`. Here is an example file:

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
      - report_file:      sunflower_500k_transposome_report.txt

If we save this as *transposome_config.yml*, then we would run `transposome` as follows:

    transposome --config transposome_config.yml

All of the results will be in the output directory that is specified in the configuration file.

**ON NAMING RESULTS**

Try to give the results and output directory descriptive identifiers that can be easily distinguished between runs. In the example above, there is some minimal information used to name the output where the species name, run parameters for calculating pairwise matches, and the number of sequence reads are used to describe the results.

**CHOOSING THE APPROPRIATE THREAD LEVEL**

The blast portion of the analysis is the most time-consuming though the run time can be greatly reduced by spreading the job over many CPU cores. The goal is use as many CPUs as are available on your machine. The above configuration would be appropriate if your machine has at least 24 CPUs (you must multiply the thread X the CPU in the configuration to determine how many CPUs will be utilized). The 'sequence_num' in the configuration file determines how many sequences go to each CPU. The optimal solution is satisfy the equation:

               ![equation](http://latex.codecogs.com/gif.latex?%5Cfrac%7Bn%7D%7Bi%7D%20%5Cgeq%20t%20%5Ctimes%20c)

where *n* is the total number of sequences, *i* is the subset size, *t* is the thread number, and *c* is the CPU number. If, 

                ![equation](http://latex.codecogs.com/gif.latex?%5Cfrac%7Bn%7D%7Bi%7D%20%3C%20t%20%5Ctimes%20c)

then you will not be using *c* CPUs; you will be using ![equation](http://latex.codecogs.com/gif.latex?%5Cfrac%7Bn%7D%7Bi%7D) CPUs instead.

