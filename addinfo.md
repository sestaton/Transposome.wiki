* **addinfo**

Some toolkits discard the FASTQ comment which results in losing the pair information (e.g., `seqtk sample`). Therefore, it is necessary to add this information back before pairing or assembly. 

    $ pairfq addinfo -i s_1_1_sample_500k.fq -o s_1_1_sample_500k_pair.fq -p 1

This is a rather simple command, we specify the forward file that has been modified with `-i` and the corrected file with `-o`. We want to add the forward pair information with `-p 1` and if this were the reverse pair we would simply say `-p 2`.

