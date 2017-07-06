Seastar applications will dump backtrace to stderr on various occasions, e.g. on abort or SIGSEGV. The backtrace may look like this:

```
    Aborting on shard 0.
    Backtrace:
      0x00000000004893ba
      0x000000000048949b
      0x00007f0f806f4a00
      0x00007f0f80357a28
      0x00007f0f8035962a
      0x000000000051acd4
      0x000000000051ad50
      0x000000000051aed3
      0x000000000079b295
      0x0000000000839668
      0x00000000008396a9
      0x0000000000c53490
      0x0000000000c8bafc
      0x0000000000c55915
      0x0000000000c575f5
      0x0000000000acb656
      0x0000000000acbc88
      0x000000000048c22f
      0x00000000004c6b83
      0x0000000000543df4
      0x000000000041deab
      0x00007f0f80343580
      0x0000000000487819
```

You can also find backtrace appended to log messages in a single-line form, like this one:
```
[shard 5] seastar - Exceptional future ignored: std::system_error (error system:32, Broken pipe), backtrace: 0x4ec903, 0x4ec961, 0x57b87f, 0x82d529, 0x4e1d6f, 0x5317d2, 0x533010, 0x58e93d, 0x7f9cae6a7dc4, 0x7f9cae3d673c
```

To resolve the backtrace, you need an un-stripped Scylla binary matching your version. If unsure if your binary is un-stripped, use `file` command to determine that:

```
$ file build/release/scylla
build/release/scylla: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, BuildID[sha1]=bf11ae9efddedcc451606140d8fdfa69005b4076, not stripped
```

There should be `not stripped` in the output.

```
[scylla-test@longevity-1-7-gce-amosbranch-scylla-db-node-50f18619-001 ~]$ file /usr/bin/scylla
/usr/bin/scylla: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), dynamically linked (uses shared libs), for GNU/Linux 2.6.32, BuildID[sha1]=a3bdc1b0a09a906facf2021fdafdec8809d999f2, stripped

[scylla-test@longevity-1-7-gce-amosbranch-scylla-db-node-50f18619-001 ~]$ file /usr/lib/debug/usr/bin/scylla.debug
/usr/lib/debug/usr/bin/scylla.debug: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), dynamically linked (uses shared libs), for GNU/Linux 2.6.32, BuildID[sha1]=a3bdc1b0a09a906facf2021fdafdec8809d999f2, not stripped
```

`scylla-debuginfo` should be installed in production environment, `scylla.debug` is not stripped.

### Resolving symbols using addr2line

To convert a multi-line backtrace to symbols, run `addr2line` like below and paste the symbols to the console to feed them to addr2line:

```
$ addr2line -Cfpi -e /usr/bin/scylla
   0x00000000004893ba
      0x000000000048949b
      0x00007f0f806f4a00
      0x00007f0f80357a28
      0x00007f0f8035962a
      0x000000000051acd4
      0x000000000051ad50
      0x000000000051aed3
      0x000000000079b295
      0x0000000000839668
      0x00000000008396a9
      0x0000000000c53490
      0x0000000000c8bafc
      0x0000000000c55915
      0x0000000000c575f5
      0x0000000000acb656
      0x0000000000acbc88
      0x000000000048c22f
      0x00000000004c6b83
      0x0000000000543df4
      0x000000000041deab
      0x00007f0f80343580
      0x0000000000487819
```

It should print an output like this:

```
operator() at /home/tgrabiec/src/scylla/seastar/core/memory.cc:195
 (inlined by) _M_invoke<> at /usr/include/c++/5.3.1/functional:1531
 (inlined by) operator() at /usr/include/c++/5.3.1/functional:1520
 (inlined by) __once_call_impl<std::_Bind_simple<memory::mem_base()::<lambda()>()> > at /usr/include/c++/5.3.1/mutex:706
future_state<frozen_mutation>::~future_state() at /home/tgrabiec/src/scylla/seastar/core/future.hh:167
 (inlined by) future_state<frozen_mutation>::operator=(future_state<frozen_mutation>&&) at /home/tgrabiec/src/scylla/seastar/core/future.hh:184
std::_Deque_base<clustering_row, std::allocator<clustering_row> >::~_Deque_base() at /usr/include/c++/5.3.1/bits/stl_deque.h:662
 (inlined by) std::deque<clustering_row, std::allocator<clustering_row> >::~deque() at /usr/include/c++/5.3.1/bits/stl_deque.h:1039
flush_reader::operator()() at /home/tgrabiec/src/scylla/seastar/core/shared_ptr.hh:185
...
```

To resolve a single-line backtrace, pass it as addr2line arguments, like this:

```
$ addr2line -Cfpi -e /usr/bin/sylla 0x4ec903, 0x4ec961, 0x57b87f, 0x82d529, 0x4e1d6f, 0x5317d2, 0x533010, 0x58e93d, 0x7f9cae6a7dc4, 0x7f9cae3d673c
```

### What if I have a stripped binary

If you see `stripped` in the output of `file` then you need fetch debug info file for your binary. See [this page](https://github.com/scylladb/scylla/wiki/How-to-install-scylla-debug-info) on how to do that.

The debug info file should get installed in `/usr/lib/debug/.build-id/${x}/${y}.debug` where ${x} and ${y} form the BuildID of the binary. You can find BuildID in the output of `file` command.

For example, if BuildID is `bf11ae9efddedcc451606140d8fdfa69005b4076`, then the debug info is in 

```
/usr/lib/debug/.build-id/bf/11ae9efddedcc451606140d8fdfa69005b4076.debug
```

Then run `eu-unstrip` like this:

```
eu-unstrip /usr/bin/scylla /usr/lib/debug/.build-id/bf/11ae9efddedcc451606140d8fdfa69005b4076.debug
```

It will merge the binary with the debug info file and put the result in the debug info file. After that, you can use `/usr/lib/debug/.build-id/bf/11ae9efddedcc451606140d8fdfa69005b4076.debug` to resolve symbols instead of `/usr/bin/scylla`.


## Tests binaries

Test binaries are stripped by default and --test-debuginfo must be passed to configure in order to get them unstripped.