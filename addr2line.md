
# Using addr2line:

Some tools in Scylla like the stalled task detector can gives cryptic traces like:


    0x00000000006d3618$
    0x000000000041e38a$
    0x0000000000422e46$
    0x00007f46545d65bf$
    0x000000000084c3d1$
    0x0000000001d8f0e6$
    0x0000000001d8ae5a$
    0x0000000001d816ba$
    0x0000000001d7535e$
    0x0000000001d69405$
    0x0000000001d42a1a$
    0x00000000011a2f46$
    0x000000000111c1d6$
    0x0000000001124a83$
    0x0000000001153c5d$
    0x0000000001141e68$
    0x0000000001137460$
    0x0000000001124bdf$
    0x0000000001143309$
    0x00000000011440d9$
    0x00000000011447c8$
    0x0000000001137776$
    0x0000000001124d03$
    0x000000000111c31c$
    0x000000000111ee75$
    0x000000000113c680$
    0x000000000113c75f$
    0x000000000113c846$
    0x00000000011850cb$
    0x000000000118550a$
    0x0000000000458653$
    0x000000000045f07f$
    0x0000000000a7873b$
    0x00000000011222e8$
    0x00007f465421f400$

Save them in a file and do:

    cat this_file|addr2line -iCpf -e ./path/of/binary/that/generated/the/trace

If addr2line gives you some garbage check that your binary is not stripped.

Tests are stripped by default you must pass  --test-debuginfo to configure and recompile to be able to use addr2line.