On some Linux distributions, you may see an error message when you try to run `perl Makefile.PL`. Here are some suggestions for resolving these issues. If you see a message like:

    [ERROR]: Encountered problems trying to compile source. Contact the author if you are unable to resolve this issue.

    Here are the errors: main_community.cpp:112:29: error: ‘getpid’ was not declared in this scope. Exiting.

Try editing the file `src/main_commmunity` and add "#include <unistd.h>" before the other include lines. Then, just run `perl Makefile.PL` again see if that solves the issue.

On some Macs, you may also encounter some issues depending on your compiler and glibc. If you encounter this message after running `perl Makefile.PL`:


Edit the file `src/graph_binary.h` by commenting out he line "#include <malloc.h>" and add the line "#include <stdlib.h>" below that.

