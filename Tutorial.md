My goal in developing Transposome was to allow users to develop custom analysis pipelines, thereby making it easy to repeat certain procedures or combine Transposome methods with other code in creative ways. What follows are a number of computational recipes, divided into separate topics, that are intended you give you an idea of what can be done. These are working examples so they can be used as is. 

### Working with sequences

1. Generate *n* samples of *i* reads from a file

```perl
#!/usr/bin/env perl

use strict;
use warnings;

my $usage = "$0 seqfile.fas\n";
my $infile = shift or die $usage;

for my $sample_size (qw(100_000 200_000 300_000 400_000 500_000)) {

    my $sequtil = Transposome::SeqUtil->new( file => $infile, sample_size => $sample_size , no_store => 1);
$sequtil->sample_seq;
```


### Working with mgblast reports


### Annotating clusters

### Running the full analysis for a range of parameters

