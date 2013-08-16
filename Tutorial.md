My goal in developing Transposome was to allow users to develop custom analysis pipelines, thereby making it easy to repeat certain procedures or combine Transposome methods with other code in creative ways. What follows are a number of computational recipes, divided into separate topics, that are intended you give you an idea of what can be done. These are working examples so they can be used as is. The examples start out simple and we will see how to put them all together at the end of this tutorial.

### Working with sequences

1. [Generate *n* samples of *i* reads from a file](#seqex1)

2. [Store sequences for easy retrieval](#seqex2)

3. [Sampling two paired end files and interleaving them](#seqex3)

------------------------------------------------------------------------------------------------------------

Generate *n* samples of *i* reads from a file<a id="seqex1"></a>

```perl
#!/usr/bin/env perl                                                                                                                                                    

use strict;
use warnings;
use autodie qw(open);
use Transposome::SeqUtil;

my $usage = "$0 seqfile.fas\n";
my $infile = shift or die $usage;
my $outfile = $infile;
$outfile =~ s/\.fa.*//;

for my $sample_size (qw(100_000 200_000 300_000 400_000 500_000)) {
    my $sequtil = Transposome::SeqUtil->new( file => $infile, sample_size => $sample_size , no_store => 1);
    my $out = $outfile."_$sample_size".".fasta";
    open STDOUT, '>', $out;
    $sequtil->sample_seq;
    close STDOUT;
}
```

Store sequences for easy retrieval<a id="seqex2"></a>

```perl
#!/usr/bin/env perl

use 5.012;
use strict;
use warnings;
use Transposome::SeqUtil;

my $usage = "$0 seqfile.fas\n";
my $infile = shift or die $usage;

my $seq_obj = Transposome::SeqUtil->new( file => $infile, in_memory => 0 ); 
my ($seqs, $seqct) = $seq_obj->store_seq;

## now you can do a number of things, e.g., get a count
say "There are $seqct sequences in $infile.";

## retrieve a specific record, here the 'some_id_1' sequence
while (my ($id, $seq) = each %$seqs) {
    if ($id eq 'some_id_1') {
        say join "\n", ">".$id, $seq;
    }
}

```

Sampling two paired end files and interleaving them<a id="seqex3"></a>

```perl
#!/usr/bin/env perl                                                                                                                                                    

use strict;
use warnings;
use autodie qw(open);
use Getopt::Long;
use Transposome::SeqUtil;
use Transposome::SeqIO;

my $usage = "$0 -f seqfile_1.fastq -r seqfile_2.fastq -of format -s sample_size\n";
my $pair1;
my $pair2;
my $format;
my $sample_size;

GetOptions(
           'f|pair1=s'       => \$pair1,
           'r|pair2=s'       => \$pair2,
           's|sample_size=i' => \$sample_size,
           'of|format=s'     => \$format,
    );

my %sequtils = (
    'pair1' => Transposome::SeqUtil->new( file       => $pair1, 
                                         sample_size => $sample_size , 
                                         no_store    => 1,
                                         seed        => 100 ),

    'pair2' => Transposome::SeqUtil->new( file       => $pair2,
                                         sample_size => $sample_size ,
                                         no_store    => 1,
                                         seed        => 100 ),
    );

$pair1 =~ s/\.[^.]+$//;; $pair2 =~ s/\.[^.]+$//;;

my $pair1_out = $pair1."_$sample_size".".$foramt";
my $pair2_out = $pair2."_$sample_size".".$format";
open STDOUT, '>', $pair1_out;
$sequtils{pair1}->sample_seq;
close STDOUT;

open STDOUT, '<', $pair2_out;
$sequtils{pair2}->sample_seq;
close STDOUT;

my %seqios = (
    'pair1' => Transposome::SeqIO->new( file => $pair1_out ),

    'pair2' => Transposome::SeqIO->new( file => $pair2_out ),
    );

my $pair1fh = $seqios{pair1}->get_fh;
my $pair2fh = $seqios{pair2}->get_fh;

while (my $seq1 = $seqios{pair1}->next_seq($pair1fh)) {
    while (my $seq2 = $seqios{pair2}->next_seq($pair2fh)) {
        if ($seq1->get_id eq $seq2->get_id) {
            if ($format =~ /fasta/i) {
                say join "\n", ">".$seq1->get_id, $seq2->get_seq;
                say join "\n", ">".$seq2->get_id, $seq2->get_seq;
            }
            elsif ($format =~ /fastq/i && $seq1->has_qual && $seq2->has_qual) {
                say join "\n", "@".$seq1->get_id, $seq2->get_seq, '+', $seq2->get_qual;
                say join "\n", "@".$seq2->get_id, $seq2->get_seq, '+', $seq2->get_qual;
            }
        }
    }
}
```


### Sorting pairwise matches to graph edges

1. [Test a range of parameters for filtering pairwise matches](#pairfinderex1)

2. [Vary the threshold for joining clusters](#pairfinderex2)

------------------------------------------------------------------------------------------------------------

Test a range of parameters for filtering pairwise matches<a id="pairfinderex1"></a>
```perl
#!/usr/bin/env perl                                                                                                                                                    

use strict;
use warnings;
use autodie qw(open);
use Transposome::PairFinder;

my $usage = "$0 seqfile.fas results_dir\n";
my $infile = shift or die $usage;
my $results_dir = shift or die $usage;

for my $pid (qw(90.0 85.0 80.0)) {
    for my $fcov (qw(0.60 0.55 0.50)) {
        my $blast_res = Transposome::PairFinder->new( file              => $infile,  
                                                      dir               => $results_dir,
                                                      in_memory         => 1,
                                                      percent_identity  => $pid,
                                                      fraction_coverage => $fcov );

        my ($idx_file, $int_file, $hs_file) = $blast_res->parse_blast;
    }
}

```

Vary the threshold for joining clusters<a id="pairfinderex2"></a>

```perl
#!/usr/bin/env perl                                                                                                                                                    

use strict;
use warnings;
use autodie qw(open);
use Transposome::Cluster;

my $usage = "$0 seqfile.fas results_dir\n";
my $infile = shift or die $usage;
my $results_dir = shift or die $usage;

my $cluster = Transposome::Cluster->new( file            => $int_file, 
                                         dir             => $results_dir,
                                         merge_threshold => $cmerge_threshold,
                                         cluster_size    => $cluster_size );

my $comm = $cluster->louvain_method;
my $cluster_file = $cluster->make_clusters($comm, $idx_file);
my ($read_pairs, $vertex, $uf) = $cluster->find_pairs($cluster_file, $config->{report_file});
my $memstore = Transposome::SeqUtil->new( file => $config->{sequence_file}, in_memory => $config->{in_memory} );
my ($seqs, $seqct) = $memstore->store_seq;
my ($cls_dir_path, $cls_with_merges_path, $cls_tot) = $cluster->merge_clusters($vertex, $seqs, 
                                                                               $read_pairs, $config->{report_file}, $uf);
```




### Annotating clusters

1. [Vary parameters for annotating clusters](#annoex1)

------------------------------------------------------------------------------------------------------------

Vary parameters for annotating clusters<a id="annoex1"></a>

```perl
#!/usr/bin/env perl                                                                                                                                                    

use strict;
use warnings;
use autodie qw(open);
use Transposome::Annotation;

my $cluster_file = '/path/to/cluster_file.cls';
my $seqct = 'total_seqs_in_analysis';  # Integer
my $cls_tot = 'total_reads_clustered'; # Integer

for my $evalue (qw(10 1 1e-5 1e-10)) {
    my $annotation = Transposome::Annotation->new( database  => 'repeat_db.fas',
                                                   dir       => 'outdir',
                                                   file      => 'report.txt',
                                                   evalue    => $evalue );

    my ($anno_rp_path, $anno_sum_rep_path, $total_readct,                                                                           
        $rep_frac, $blasts, $superfams) = $annotation->annotate_clusters($cluster_file, $seqct, $cls_tot);
    
 
    $annotation->clusters_annotation_to_summary($anno_rp_path, $anno_sum_rep_path, $total_readct,
                                                $seqct, $rep_frac, $blasts, $superfams, $report);
}
```
### Running the full analysis for a range of parameters

Here we put all of these examples together.

```perl
#!/usr/bin/env perl

use 5.012;
use strict;
use warnings;
use Getopt::Long;
use Transposome;
use Transposome::PairFinder;
use Transposome::Cluster;
use Transposome::SeqUtil;
use Transposome::Annotation;
use Transposome::Run::Blast;

my $seq_file;
my $out_dir;
my $rep_file;
my $cpu;
my $thread;
my $seq_num;

GetOptions(


#
# get configuration using Transposome class
#
my $trans_obj = Transposome->new_with_options();

my $config = $trans_obj->get_config;

#
# perform the all vs. all blast
#
my $blast = Transposome::Run::Blast->new( file      => $config->{sequence_file},
                                          dir       => $config->{output_directory},
                                          threads   => $config->{thread},
                                          cpus      => $config->{cpu},
                                          seq_num   => $config->{sequence_num},
                                          report    => $config->{report_file} );

my $blastdb = $blast->run_allvall_blast;

#
# parse mglblast results to find best scoring pairwise matches
#
my $blast_res = Transposome::PairFinder->new( file              => $blastdb,  
                                              dir               => $config->{output_directory},
                                              in_memory         => $config->{in_memory},
                                              percent_identity  => $config->{percent_identity},
                                              fraction_coverage => $config->{fraction_coverage} );

my ($idx_file, $int_file, $hs_file) = $blast_res->parse_blast;

#
# cluster sequences and analyze groupings
#
my $cluster = Transposome::Cluster->new( file            => $int_file,
                                         dir             => $config->{output_directory},
                                         merge_threshold => $config->{merge_threshold},
                                         cluster_size    => $config->{cluster_size} );

my $comm = $cluster->louvain_method;
my $cluster_file = $cluster->make_clusters($comm, $idx_file);
my ($read_pairs, $vertex, $uf) = $cluster->find_pairs($cluster_file, $config->{report_file});
my $memstore = Transposome::SeqUtil->new( file => $config->{sequence_file}, in_memory => $config->{in_memory} );
my ($seqs, $seqct) = $memstore->store_seq;
my ($cls_dir_path, $cls_with_merges_path, $cls_tot) = $cluster->merge_clusters($vertex, $seqs, 
                                                                               $read_pairs, $config->{report_file}, $uf);

#
# annotation clusters and generate whole-genome summary of results
#
my $annotation = Transposome::Annotation->new( database  => $config->{repeat_database},
                                               dir       => $config->{output_directory},
                                               file      => $config->{report_file} );

my ($anno_rp_path, $anno_sum_rep_path, $total_readct,                                                                           
    $rep_frac, $blasts, $superfams) = $annotation->annotate_clusters($cls_dir_path, $seqct, $cls_tot);

$annotation->clusters_annotation_to_summary($anno_rp_path, $anno_sum_rep_path, $total_readct,
                                            $seqct, $rep_frac, $blasts, $superfams, $config->{report_file});
```
