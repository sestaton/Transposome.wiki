If any of the Transposome tests fail, it may be because you do not have all of the dependencies installed. If you are unsure, just try to install Transposome and see if it is successful.

A modified version of megablast called [mgblast](http://sourceforge.net/projects/gicl/files/other/) is required for doing the all vs. all BLAST prior to clustering. This program is used because it is very memory efficient, making it possible to execute many threads with very little resource usage. Below is an example script (assuming Ubuntu as the OS) to download and install mgblast.

```bash
#!/bin/bash

wget sourceforge.net/projects/gicl/files/mgblast.tar.gz && tar xzf mgblast.tar.gz
cd mgblast
dir=`pwd`
sed "s,NCBIDIR = .*,NCBIDIR = $dir/ncbi," Makefile > Makefile.bak
mv Makefile.bak Makefile

# in the following command, omit lesstif2-dev on Ubuntu 14.04
sudo apt-get -y install csh xorg-dev openbox lesstif2-dev
wget ftp://ftp.ncbi.nih.gov/toolbox/ncbi_tools/old/20060507/ncbi.tar.gz && tar xzf ncbi.tar.gz

# yes, this has to be run three times and it is very, very noisy
./ncbi/make/makedis.csh 2>&1 > /dev/null
./ncbi/make/makedis.csh 2>&1 > /dev/null
./ncbi/make/makedis.csh 2>&1 > /dev/null

## Compile mgblast
make
```

You may want to keep this program in a custom location, but it must be in your PATH variable.

The program `formatdb` is also required, and it was compiled with the NCBI Toolkit above. Just add the ncbi '/bin' directory to your PATH so the programs can be found by Transposome. 

The final thing to do is install NCBI BLAST+ if it is not alread installed. This can be done with the following command (assuming Ubuntu as the OS):

```
sudo apt-get -y install ncbi-blast+
```

## Installing Perl

It is likely that Perl is already installed on your machine however, I recommend using the following approach to make installation easier and to avoid messing with the system Perl. This can be set up very easily using [perlbrew](http://perlbrew.pl/). Just copy the commands below in a terminal window.

    \curl -L http://install.perlbrew.pl | bash
    echo "source ~/perl5/perlbrew/etc/bashrc" >> ~/.bashrc
    source ~/.bashrc
    perlbrew install perl-5.20.1 -Dusethreads
    perlbrew switch perl-5.20.1
    perlbrew install-cpanm

This will set up Perl in your home directory under the "perl5" directory and will ensure that you don't use the system Perl. The last command installs [cpanminus](https://metacpan.org/pod/distribution/App-cpanminus/bin/cpanm), a friendly package manager for Perl. At this point you can install Transposome with one command:

    cpanm git://github.com/sestaton/Transposome.git

If you run into any issues with this command please follow the instructions under the "INSTALLATION" section of the README file, and see below.

**RESOLVING ISSUES**

Note that these instructions may have to be modified slightly depending on your operating system. If you run into any issues please let me know and I'll be happy to help. 
