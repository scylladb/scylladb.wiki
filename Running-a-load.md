* Run Urchin, in the Urchin source directory:

```bash
rm -r tmp
mkdir tmp
ninja build/release/seastar
build/release/seastar --datadir `pwd`/tmp --commitlog-directory `pwd`/tmp --seed-provider-parameters seeds=127.0.0.1 --smp 1
```

* Run cassandra-stress

```./cassandra-stress write n=1000000 -mode cql3 simplenative prepared -rate threads=4```
