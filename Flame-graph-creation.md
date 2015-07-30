    git clone https://github.com/brendangregg/FlameGraph
    cd FlameGraph
    sudo perf record --call-graph dwarf -p $(pgrep scylla)
    sudo perf script | `pwd`/stackcollapse-perf.pl | `pwd`/flamegraph.pl > flame.svg

