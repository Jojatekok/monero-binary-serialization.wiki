## References
- [src/serialization/serialization.h](//github.com/monero-project/bitmonero/blob/54fbf2afb3bc029823ed6c200e08bd21fe42ac10/src/serialization/serialization.h)
- [contrib/epee/include/serialization/keyvalue_serialization.h](//github.com/monero-project/bitmonero/blob/1b8a68f6c1abcf481652c2cfd87300a128e3eb32/contrib/epee/include/serialization/keyvalue_serialization.h)

## Guide

- `BEGIN_SERIALIZE()` is used to indicate the beginning of a serialization block
    - `BEGIN_SERIALIZE_OBJECT()`
- `END_SERIALIZE()` is used to indicate the end of a serialization block

- `VARIANT_TAG(Archive, Type, Tag)` adds a tag to an archive

- `FIELD(f)` or `VALUE(Value)` adds a field's value (`f`) to the archive, tagged automatically
- `FIELD_N(t, f)` adds a field `f` with a tag `t` to the archive
- `FIELDS(f)` adds a field value (`f`) to the archive without tagging

- `VARINT_FIELD(f)` adds a varint `f` to the archive, tagged automatically
- `VARINT_FIELD_N(t, f)` adds a varint `f` with a tag `t` to the archive