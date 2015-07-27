git clone https://github.com/datastax/cpp-driver
Build instructions and dependencies: http://datastax.github.io/cpp-driver/topics/building/
Mainly:

    mkdir cpp-driver/build
    cd cpp-driver/build
    cmake ..
    make

Build examples/perf:
     cd examples/perf
     gcc perf.c -o perf -lcassandra -luv -L../../build -I../../include/

Run:
     First connect to C* with cqlsh and create the keyspace and table:

Later, run the perf program:
     LD_LIBRARY_PATH=$LD_LIBRARY_PATH:../../build ./perf


