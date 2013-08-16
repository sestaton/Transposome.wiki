This guide is aimed at helping people to add or modify methods in Transposome. If you just want to use Transposome to create you own custom analysis pipeline, I recommend you read the **Tutorial**. Otherwise, read on!

------------------------------------------------------------------------------------------------------------

## Introduction

This brief document assumes you are comfortable with Perl and Object-Oriented Programming (OOP) concepts. Transposome uses an object system for Perl 5 called [Moose](http://moose.iinteractive.com/). In order to dig into the guts of Transposome, you need to at least scratch the surface of how Moose works. I recommend reading the [Moose manual](http://search.cpan.org/dist/Moose/lib/Moose/Manual.pod) followed by the [Moose cookbook](http://search.cpan.org/dist/Moose/lib/Moose/Cookbook.pod). Moose is actually built on top of [Class::MOP](http://search.cpan.org/~ether/Moose-2.1005/lib/Class/MOP.pm) and this module provides the Meta Object Protocol (MOP) for Moose. This is one of the most powerful features because it provides an easy way to introspect your classes. For example, here is an easy way to get all the methods of a class from the MOP:

```perl
#!/usr/bin/env perl                                                                                                                                                    

use 5.012;
use strict;
use warnings;
use Transposome::Cluster;

my $meta = Transposome::Cluster->meta;

for my $method ($meta->get_all_methods) {
    if ($method->fully_qualified_name  =~ /^Transposome/) {
        say $method->fully_qualified_name;
    }
}
```

This is somewhat contrived and you can do much more powerful things like add attributes to a class through the MOP. Though, it is already a pretty cool way to get at the code, without actually reading all the code, as you often have to do with base Perl packages. The point is, the MOP provides a fast and easy way to introspect a class. Though, a more thorough explanation can be found by simply typing `perldoc` followed by the name of the class (e.g., `perldoc Transposome::Cluster`). Below are some examples.

## Modifying a method

## Adding a method
