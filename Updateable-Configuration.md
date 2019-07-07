# Introduction
Scylla source of configuration is `config.cc` that is read from `scylla.yml`.
Following PR [#4559](https://github.com/scylladb/scylla/pull/4559/files) It is now possible to modify
the configuration file, send a `kill SIGHUP` to scylla and the configuration will be re-read from the file.

There are some changes that need to be done in the code so that the new configuration will take effect.

## Using the API to validate the configuration
When changing the configuration you can use the API to check the current value of a parameter.

`curl -X GET http://{ip}:10000/v2/config/{name}`

For example, if your Scylla server is using 172.17.0.2 and you want to check the value of `172.17.0.2`

Use:

`curl -X GET "http://172.17.0.2:10000/v2/config/auto_adjust_flush_quota"`