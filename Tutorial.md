My goal in developing Transposome was to allow users to develop custom analysis pipelines, thereby making it easy to repeat certain procedures or combine Transposome methods with other code in creative ways. What follows are a number of computational recipes, divided into separate topics, that are intended you give you an idea of what can be done. These are working examples so they can be used as is. The examples start out simple and we will see how to put them all together at the end of this tutorial.

### Working with sequences

1. Generate *n* samples of *i* reads from a file

```perl
#!/usr/bin/env perl                                                                                                                                                    

use strict;
use warnings;
use autodie qw(open);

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


### Sorting pairwise matches to graph edges

```perl
#!/usr/bin/env perl                                                                                                                                                    

use strict;
use warnings;
use autodie qw(open);

my $usage = "$0 seqfile.fas results_dir\n";
my $infile = shift or die $usage;
my $results_dir = shift or die $usage;

my $blast_res = Transposome::PairFinder->new( file              => $infile,  
                                              dir               => $results_dir,
                                              in_memory         => 1,
                                              percent_identity  => 85.0,
                                              fraction_coverage => 0.55 );

my ($idx_file, $int_file, $hs_file) = $blast_res->parse_blast;

my $blast_res = Transposome::PairFinder->new( file              => $infile,  
                                              dir               => $results_dir,
                                              in_memory         => 1,
                                              percent_identity  => 80.0,
                                              fraction_coverage => 0.50 );

my ($idx_file, $int_file, $hs_file) = $blast_res->parse_blast;

```



### Annotating clusters

### Running the full analysis for a range of parameters

