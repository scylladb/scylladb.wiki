Quick n' dirty
---------------

```
$ perf record --call-graph=dwarf ./build/release/scylla
$ perf script perf.data > out.perf
$ stackcollapse-perf.pl out.perf > out.folded # This might take a long time
$ flamegraph.pl out.folded > out.svg
```

The tools `stackcollapse-perf.pl` and `flamegraph.pl` are from the [FlameGraph](https://github.com/brendangregg/FlameGraph) project.