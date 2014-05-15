The sequence identifiers in the custom database should be in RepBase format. Here is an example:

    >GYPSY68-LTR_AG	Gypsy	Anopheles gambiae
    tgtggtatgtgagagtagcagtgtgggtgtgcgggcagtaggaggttggacggaataaagagcagacgtg
    tgttactgtagttccggtgttttcgatggaatatcaca

That is, ">" followed by the repeat name, then a tab is followed by the superfamily name, and last, another tab is followed by the source "genus species" separated by a space.

The repeat names should follow the convention for naming TEs. For example, here is an example of a *Copia* element from sunflower.

    >RLC-amov-1_Contig40_HLAB-P347K0_25829_34256	Copia	Helianthus annuus
    cccttcgatggaagtctgatctttcgatcagtattcctgatccttcgacaggttcaacatcgatagatgat
    ...

In the repeat name above, you can see the superfamily (RLC), followed by the family (amov), the specific element in this family (1), and the source location (Contig40_HLAB-P347K0_25829_34256). There is some variation on this format where you might also see something like:

    >RLC_amov_1_Contig40_HLAB-P347K0_25829_34256	Copia	Helianthus annuus
    cccttcgatggaagtctgatctttcgatcagtattcctgatccttcgacaggttcaacatcgatagatgat
    ...

That is, underscores instead of hyphens in the repeat name. This is not important, either is fine.

If, for example, you have a library of custom repeats for your species that you would like to use for annotation, you may format this data using the following script:

```perl
#!/usr/bin/env perl

use 5.012;
use strict;
use warnings;
use Transposome::SeqIO;

my $usage = "\n$0 infile > outfile\n";
my $infile = shift or die $usage;

my $seqio = Transposome::SeqIO->new( file => $infile );

while (my $seq = $seqio->next_seq) {
    # format ID
    my $id = $seq->get_id;
    $id =~ s/-|*/_/g;

    # format sequence
    my $nt = $seq->get_seq;
    $nt =~ s/.{60}\K/\n/g;
   
    if ($id =~ /^RLG/) {
        say join "\n", ">".$id."\t"."Gypsy"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^RLC/) {
        say join "\n", ">".$id."\t"."Copia"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^DHH/) {
        say join "\n", ">".$id."\t"."Helitron"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^DTA/) {
        say join "\n", ">".$id."\t"."hAT"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^DTC/) {
        say join "\n", ">".$id."\t"."CACTA"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^DTH/) {
        say join "\n", ">".$id."\t"."PIF/Harbinger"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^DTM/) {
        say join "\n", ">".$id."\t"."Mutator"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^DTT/) {
        say join "\n", ">".$id."\t"."Tc1/Mariner"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^PPP/) {
        say join "\n", ">".$id."\t"."Penelope"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^RIL/) {
        say join "\n", ">".$id."\t"."L1"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^RIT/) {
        say join "\n", ">".$id."\t"."RTE"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^RLX/) {
        say join "\n", ">".$id."\t"."Unknown_LTR"."\t"."Helianthus annuus", $nt;
    }
    elsif ($id =~ /^RST/) {
        say join "\n", ">".$id."\t"."tRNA"."\t"."Helianthus annuus", $nt;
    }
    else {
        # should never get here, but the data may be malformed
        say STDERR "\n[ERROR]: ",$seq->get_id," does not seem to match known TE superfamilies";
    }
}

```

Formatting the ID to remove certain characters (for example, "*" and "-") is important because RepBase identifiers by default will cause problems with BLAST+.