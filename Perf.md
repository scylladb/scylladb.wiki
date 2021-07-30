Quick n' dirty
---------------

Record profiling data:
```
$ perf record --call-graph=dwarf ./build/release/scylla # Profile entire run
$ perf record --call-graph dwarf -p $(pgrep scylla) # Attach to running process
```

Analyze the recorded data:
```
$ perf script perf.data > out.perf
$ stackcollapse-perf.pl out.perf > out.folded # This might take a long time
$ flamegraph.pl out.folded > out.svg
```

The tools `stackcollapse-perf.pl` and `flamegraph.pl` are from the [FlameGraph](https://github.com/brendangregg/FlameGraph) project.

Cloning FlameGraph project:
```
git clone https://github.com/brendangregg/FlameGraph
cd FlameGraph
```

*Note: `--call-graph` limits the size of collected stacks to 8kB. This may result in incomplete and mostly useless flamegraphs in some cases. Increasing that limit may help, e.g.: `perf record --call-graph dwarf,65000 <path to scylla>`.*

Other tools
-----------
* [Hotspot](https://github.com/KDAB/hotspot) provides a GUI for analysis of perf data.
* [pmu-tools](https://github.com/andikleen/pmu-tools) contain, among other things:
  * `ocperf.py` that simplifies accessing CPU-model specific counters
  * `toplev.py` for doing top-down analysis (more [here](https://github.com/andikleen/pmu-tools/wiki/toplev-manual))
* [Intel VTune](https://software.intel.com/en-us/vtune) provides similar functionality to perf+hotspot pair and has a free community licence that permits commercial use.
* [Tomek's scripts](https://github.com/tgrabiec/perf-scripts) provide tools for analyzing scheduling issues

See also
--------

* https://docs.scylladb.com/kb/use-perf/
* https://docs.scylladb.com/kb/flamegraph/