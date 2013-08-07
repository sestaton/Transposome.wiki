On some Linux distributions, you may see an error message when you try to run `perl Makefile.PL`. Here are some suggestions for resolving these issues. If you see a message like:

    [ERROR]: Encountered problems trying to compile source. Contact the author if you are unable to resolve this issue.

    Here are the errors: main_community.cpp:112:29: error: ‘getpid’ was not declared in this scope. Exiting.

Try editing the file `src/main_commmunity` and add "#include \<unistd.h\>" before the other include lines. Then, just run `perl Makefile.PL` again see if that solves the issue.

On some Macs, you may also encounter some issues depending on your compiler. If you encounter this message after running `perl Makefile.PL`:

    [ERROR]: Encountered problems trying to compile source. Contact the author if you are unable to resolve this issue.

    Here are the errors: graph_binary.h:23:20: error: malloc.h: No such file or directory. Exiting.

Edit the file `src/graph_binary.h` by commenting out the line "#include \<malloc.h\>" line (i.e., change the line "#include \<malloc.h\>" to "//#include \<malloc.h\>".

