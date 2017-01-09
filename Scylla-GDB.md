
# Configuring scylla-gdb

Add in ~/.gdbinit 

    add-auto-load-safe-path ~/scylla/scylla-gdb.py

# Starting Scylla with scylla-gdb

    gdb --args /path/to/scylla --developer-mode=1

# Ignoring spurious signals

    (gdb) handle SIG34 nostop noprint pass
    (gdb) handle SIGUSR1 nostop noprint pass