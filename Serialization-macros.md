## Guide

Please keep in mind that serialization tags are not serialized for binary archives. For example, the `FIELDS(f)` macro does the same as `FIELD_N(t, f)`.

- Serialization beginning identifiers:
    - `BEGIN_SERIALIZE()`
    - `BEGIN_SERIALIZE_OBJECT()`

- Serialization ending identifiers:
    - `END_SERIALIZE()` is used to indicate the end of a serialization block

- Field identifiers:
    - `VARIANT_TAG(Archive, Type, Tag)` adds a tag to an archive

    - `FIELD(f)` or `VALUE(Value)` adds a field's value (`f`) to the archive, tagged automatically
    - `FIELD_N(t, f)` adds a field `f` with a tag `t` to the archive
    - `FIELDS(f)` adds a field value (`f`) to the archive without tagging

    - `VARINT_FIELD(f)` adds a varint `f` to the archive, tagged automatically
    - `VARINT_FIELD_N(t, f)` adds a varint `f` with a tag `t` to the archive

## References
- [src/serialization/serialization.h](//github.com/monero-project/bitmonero/blob/54fbf2afb3bc029823ed6c200e08bd21fe42ac10/src/serialization/serialization.h)
- [contrib/epee/include/serialization/keyvalue_serialization.h](//github.com/monero-project/bitmonero/blob/1b8a68f6c1abcf481652c2cfd87300a128e3eb32/contrib/epee/include/serialization/keyvalue_serialization.h)