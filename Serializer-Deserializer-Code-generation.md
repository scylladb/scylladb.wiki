#Introduction
The serializer code generation uses a schema to create a serialize and deserialize function.
It support schema upgrade with the condition that fields can only be added.

When adding a field a default value can be given to it in case it was not present due to an interaction with an older version.

#Schema
The schema we use similar to c++ schema.
Use class or struct similar to the object you need the serializer for.
Use namespace when applicable
```
namespace gms {
class gossip_digest {
inet_address _endpoint;
int32_t _generation;
int32_t _max_version;
}

class gossip_digest_ack {
}
}

```

#Components
