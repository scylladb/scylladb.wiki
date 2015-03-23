# Chunked compression of Data File

SSTables compression allows to optionally compress the [[SSTables Data File]](SSTables Data File), which is the biggest part of the SSTable (the other parts, like the index, cannot be compressed).

Because random-access read from the data file is important (see [[SSTables Index File]](SSTables Index File) ), Cassandra implements _chunked_ compression: The uncompressed data is divided into chunks of a configurable fixed size (usually 64 KB), and each of these chunks is compressed separately and written into the compressed data file. The compressed chunks have different lengths, so we need to remember their offsets so we can seek to an arbitrary chunk containing our desired uncompressed data. This list of offsets is stored in a separate Compression Info File, described below.


# The Compression Info File
The compression info file is optional and only used if the data file is compressed. The info file specifies which compression algorithm is used and metadata for the compressed chunks in the data file.

```c
struct utf8 {
    be16 length;
    char value[length];
};

struct option {
    struct utf8 key;
    struct utf8 value;
};

struct compression_info {
    struct utf8 compressor_name;
    be32 options_count;
    struct option options[options_count];
    be32 chunk_length;
    be64 data_length;
    be32 chunk_count;
    be64 chunk_offsets[chunk_count];
};
```

# The compressed Data File

The compressed data file is a sequence of compressed chunked, each the compressed version of a fixed-sized (`chunk_length` from the Compression Info File) uncompressed chunk. Each compressed chunk is followed by a be32 (big-endian 4-byte integer) Adler32 checksum of the _compressed_ data, which can be used to verify the data hasn't been corrupted.
