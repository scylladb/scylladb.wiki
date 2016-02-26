# What is ScyllaTop

ScyllaTop is a tool that enables you to log on to a machine running scylla, and view it's current state via metrics scylla defines. In fact, scylla reports these metrics to [collectd](http://collectd.org/), a data gathering daemon. 

ScyllaTop then connects to `collectd` and presents its metrics to the user (this can be used, in fact, to also view non-scylla related metrics). 

## How to use ScyllaTop

### Configuring `collectd`

First, you need a running `collectd` service. This `collectd` service must be configured to use the `collectd` `unixsock` plugin. In `collectd`'s configuration file (on fedora: `/etc/collectd.conf`) uncomment the `LoadPlugin` line for `unixsock` so that it reads:
```
LoadPlugin unixsock
```

Later in the file you will find a commented-out configuration for this plugin. Uncomment it so that it looks something like this

```
<Plugin unixsock>
    SocketFile "/var/run/collectd-unixsock"
    SocketGroup "wheel"
    SocketPerms "0660"
    DeleteSocket false
</Plugin>
```

Pay attention to the socket group and permissions - so that you have access to it when you run ScyllaTop. after this, restart `collectd`.

### Running ScyllaTop
Run ScyllaTop like so (here I assume you are in the directory where scylla is installed):
```
$ ./tools/scyllatop/scyllatop.py
```
You can use `scyllatop.py -l` to list the available metrics, which you can specify on the command line. Metric specifications are shell patterns, so this will display all cpu-nice metrics:

```
$ ./tools/scyllatop/scyllatop.py '*cpu*nice*'
```

If you specify no metrics, ScyllaTop will try to display all the metrics it can find.

### Troubleshooting
If something doens't work, have a look at the `scyllatop.log` file in you working directory, it might contain a clue.

## Other Options
Run
```
$ ./tools/scyllatop/scyllatop.py --help
```
to see a few more options, such as configuring the path of the UNIX socket, etc.