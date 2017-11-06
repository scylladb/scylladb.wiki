# Introduction
This document intends to introduce Scylla to Scylla developers. The intent is to provide a high level overview of what Scylla is and how it works, and then divide Scylla into its various components and topics and introduce how each one works, where the relevant code is, and introduce the reader to what he or she will need to know to improve this component.
Because Scylla is a complex project with dozens of components, new developers will likely not want to read through this guide cover to cover. Rather, new developers may want to start with the introductory chapters and from there continue to the chapter or chapters related to their first assignment. However, more seasoned developers who want to get acquainted with the entire project might benefit from reading the entire document.

# What is Scylla
# Log Structured Allocator (LSA)
# Scylla's In-Memory Representation
# Mutation_reader and friends
# Ranges
Tokens and partition keys, ranges of different types (wrapping, non-wrapping, etc.), comperators, etc.
# SSTables (Cassandra 2)
# SSTables (Cassandra 3)
# Commit Log
# Memtables
# The cache
Partition and row cache, continuity, MVCC
# Compaction
# Repair
# Hinted Handoff
# Streaming
# Gossip
# Startup and Shutdown
# Messaging Service and RPC
(note that RPC is part of Seastar and should probably be documented there.
# Exception handling
# Read path
# Read paging
# Write path
# Schemas
How schemas are represented, versioned, persisted, used.
# CQL
# Thrift
# Multitasking
IO scheduler classes, CPU scheduler classes, SEDA, controllers. 
# Materialized Views
# Secondary Index
# REST API
# Logging
# Metrics
Counters
# Prometheus (and collectd etc.?)
# CQL Tracing
# Slow Command Tracing
# Light-Weight Transactions
# Batch Statements
and batch log
# Security
Audit, encryption, roles, secure REST API, etc.
# Enterprise management
# Unit tests
# Dtests
# Configuration files
# Command line
# scylla_setup
# Systemd et al.
# Call Home
# Debugging Scylla
See [[Scylla GDB]] for some hints on how to use gdb to debug scylla. See [[How to resolve backtrace]] for a description of how to resolve backtraces printed by e.g. the block detector.
