#Introduction
The serializer code generation uses a schema to create a serialize and deserialize function.
It support schema upgrade with the condition that fields can only be added.

When adding a field a default value can be given to it in case it was not present due to an interaction with an older version.

#Schema
The schema we use similar to c++ schema.
Use class or struct similar to the object you need the serializer for.
Use namespace when applicable.

Forward slashes comments are ignored until the end of the line.
```
namespace utils {
// This is a comment example
final class UUID {
    int64_t most_sig_bits;
    int64_t least_sig_bits;
}
}

namespace gms {
class gossip_digest {
    inet_address endpoint;
    // the following line demonstrate default value
    int32_t generation = 1;
    // the following line demonstrate a getter/setter function
    int32_t max_version() = 0;
}

class gossip_digest_ack {
    std::vector<gossip_digest> digests;
    std::map<inet_address, gms::endpoint_state> map;
}
}

```

#Components
1. Schema files - used by the code generation to create source and header files.
2. General serializer.hh header file that includes the definition for all general use method, it also include the auto-generated headers.
Components that need to use a serializer, include this file.
3. serializer_impl.hh include the inline function implementation with includes to the object definitions.
The auto-generated source files include this file.