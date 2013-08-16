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

$pair1 =~ s/\.[^.]+$//; $pair2 =~ s/\.[^.]+$//;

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

1. [Cluster and annotate sequences with varying genome coverage](#fullex1)

------------------------------------------------------------------------------------------------------------

Cluster and annotate sequences with varying genome coverage<a id="fullex1"></a>

```perl
#!/usr/bin/env perl

## pragmas and library imports
use 5.012;
use strict;
use warnings;
use Getopt::Long;
use File::Basename;
use Transposome::PairFinder;
use Transposome::Cluster;
use Transposome::SeqUtil;
use Transposome::Annotation;
use Transposome::Run::Blast;

## lexical vars
my $seq_file;
my $out_dir;
my $rep_file;
my $rep_db;
my $cpu;
my $thread;
my $seq_num;
my $rep_db;
my $cls_size;
my $bls_pid;
my $bls_fcov;
my $help;

GetOptions( 's|sequence_file=s'        => \$seq_file,
            'o|output_dir=s'           => \$out_dir,
            'r|report_file=s'          => \$rep_file,
            'repdb|repeat_database=s'  => \$rep_db,
            'c|cpus=i'                 => \$cpu,
            't|threads=i'              => \$thread,
            'n|sequence_num=i'         => \$seq_num,
            'pid|percent_identity=i'   => \$bls_pid,
            'fcov|fraction_coverage=f' => \$bls_fcov,
            'cls|cluster_size=i'       => \$cls_size,
            'h|help'                   => \$help,
    );

## check input
usage() and exit(0) if $help;

if (!$seq_file || !$rep_file || !$out_dir
    !$cpu || !$thread || !$seq_num) {
    say "\n[ERROR]: Command line not parsed correctly. Check input and refer to the usage. Exiting.\n";
    usage();
    exit(1);
}

$seq_num  //= 25000;
$cls_size //= 100;
$bls_pid  //= 90;
$bls_fcov //= 0.55;
my $merge_thresh = 100;
my ($iname, $ipath, $isuffix) = fileparse($rep_file, qr/\.[^.]*/);

for my $sample_size (qw(100_000 200_000 300_000 400_000 500_000)) {
    my $sequtil = Transposome::SeqUtil->new( file => $seq_file, sample_size => $sample_size , no_store => 1);
    my $samp_seq = $outfile."_$sample_size".".fasta";
    open STDOUT, '>', $samp_seq;
    $sequtil->sample_seq;
    close STDOUT;

    my $samp_rep = $iname."_$sample_size".$isuffix;
    my $samp_dir = $out_dir."_$sample_size";

    # 
    # perform the all vs. all blast
    #
    my $blast = Transposome::Run::Blast->new( file      => $samp_seq,
                                              dir       => $samp_dir,
                                              threads   => $thread,
                                              cpus      => $cpu,
                                              seq_num   => $seq_num,
                                              report    => $samp_rep );

    my $blastdb = $blast->run_allvall_blast;

    #
    # parse mglblast results to find best scoring pairwise matches
    #
    my $blast_res = Transposome::PairFinder->new( file              => $blastdb,  
                                                  dir               => $samp_dir,
                                                  in_memory         => 1,
                                                  percent_identity  => $bls_pid,
                                                  fraction_coverage => $bls_fcov );

    my ($idx_file, $int_file, $hs_file) = $blast_res->parse_blast;

    #
    # cluster sequences and analyze groupings
    #
    my $cluster = Transposome::Cluster->new( file            => $int_file,
                                             dir             => $samp_dir,
                                             merge_threshold => $merge_thresh,
                                             cluster_size    => $cls_size );

    my $comm = $cluster->louvain_method;
    my $cluster_file = $cluster->make_clusters($comm, $idx_file);
    my ($read_pairs, $vertex, $uf) = $cluster->find_pairs($cluster_file, $samp_rep);
    my $memstore = Transposome::SeqUtil->new( file => $samp_seq, in_memory => 1 );
    my ($seqs, $seqct) = $memstore->store_seq;
    my ($cls_dir_path, $cls_with_merges_path, $cls_tot) = $cluster->merge_clusters($vertex, $seqs, 
                                                                                   $read_pairs, $samp_rep, $uf);

    #
    # annotate clusters and generate whole-genome summary of results
    #
    my $annotation = Transposome::Annotation->new( database  => $repdb,
                                                   dir       => $samp_dir,
                                                   file      => $samp_rep );
    
    my ($anno_rp_path, $anno_sum_rep_path, $total_readct,                                                                           
        $rep_frac, $blasts, $superfams) = $annotation->annotate_clusters($cls_dir_path, $seqct, $cls_tot);
    
    $annotation->clusters_annotation_to_summary($anno_rp_path, $anno_sum_rep_path, $total_readct,
                                                $seqct, $rep_frac, $blasts, $superfams, $samp_rep);
    $merge_thresh += 100;
}
exit;

## subs
sub usage {
    my $script = basename($0);
    print STDERR <<END
        USAGE: $script -s seqs.fastq -o my_cluster_report.txt -n 25000 -c 2 -t 12 [-h]

 Required:
 -s|sequence_file       :       A Fasta/q file to analyze for repeats
 -r|report_file         :       A file to put the clustering statistics.
 -o|output_dir          :       A name for the output to be written.
 -c|cpus                :       The number of  CPUs to use for each blast process.
 -t|threads             :       The number of parallel blast processes to run.
                                (NB: threads X cpus should be less than or equal to the number
                                of CPUs on your machine.)
 -repdb|repeat_database :       A sequence file of repeats to be used for annotation.

 Options:
-pid|percent_identity   :       Percent identity between pairwise matches in all vs. all blast (Default: 90).
-fcov|fraction_coverage :       The fraction coverage between pairwise matches in all vs. all blast (Default: 0.55).
-cls|cluster_size       :       The minimum size of a cluster to be used for annotation (Default: 100).
-n|sequence_num         :       The number of sequences to submit to each blast process (Default: 25000).
-h|help                 :       Print a usage statement.

END
}

```
