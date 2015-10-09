* Run Scylla, in the Scylla source directory:

```bash
rm -r tmp
mkdir tmp
ninja build/release/scylla
build/release/scylla --datadir tmp --commitlog-directory tmp --seed-provider-parameters seeds=127.0.0.1 --smp 1
```

* Run cassandra-stress. It is available from the Java Cassandra directory (after compilation), in tools/bin/cassandra-stress.

```bash
./cassandra-stress write n=1000000 -mode cql3 simplenative prepared -rate threads=4
```