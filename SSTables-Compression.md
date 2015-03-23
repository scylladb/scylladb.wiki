# Chunked compression of Data File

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

