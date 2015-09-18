Scylla supports versions ka and la of the SSTable format[1], meaning that your C* version should be 2.1.* for compatibility. That's the most important requirement when migrating your data to Scylla. The migration itself should be fairly simple. 

Migrating Data Directory
-----
Default data directory of Scylla is: /var/lib/scylla/data. Migration will be about copying your C* data to /var/lib/scylla/data. The copy will guarantee that your original data is preserved. Another option is to either soft or hand link /var/lib/scylla/data to your Cassandra data directory. Yet another option is to use Scylla parameter `--datadir <path/to/data dir>`, which will allow your data directory to be anywhere you want.

About Commit log Directory
-----
Default commitlog directory of Scylla is: /var/lib/scylla/commitlog. Commit log content of C* commitlog directory can be ignored (TBD: explain the reason). If you want to specify a commitlog directory, use the Scylla parameter `--commitlog-directory <path/to/commitlog dir>`.

Migrating cassandra.yaml config file
-----
Please note that Scylla has it own config files at /path/to/scylla/conf. However, you can also choose to use the C* one using the Scylla parameter --config-files `<path/to/yaml config file>`.

[1] Note that counter cell isn't supported by Scylla.