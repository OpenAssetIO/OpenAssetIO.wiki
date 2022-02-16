# What

Detail prior art in extensible schema representations.

# Why

The implementation of `Specification` types must be extensible by hosts/managers and must work in arbitrary programming languages. Other projects have implementations of similar "schema"-like data structures, which we should learn from before reinventing the wheel.

# Prior art

## OpenTimelineIO


### Summary

Of particular interest for OpenAssetIO specifications is the OTIO `TypeRegistry` and how both C++ and Python plugins are able to implement unambiguous properties (member variables in C++ and `@property`s in Python), but fall back to an `UnknownSchema` default dict-like interface for unrecognized data.

### Details

The [.otio format](https://opentimelineio.readthedocs.io/en/latest/tutorials/otio-file-format-specification.html#example) is a JSON-based format. 

The key addition is magic `OTIO_SCHEMA` string  properties that detail a schema identifier and version (dot-delimited). During parsing, a registry is queried to map the schema identifier/version to a class. If no class is found then an `UnknownSchema` is used. 

The JSON properties following on from the `OTIO_SCHEMA` property give the data required to instantiate an instance of the object registered to the schema. The values of these properties can be a JSON dictionary, where the first property of that child dictionary is a (different) `OTIO_SCHEMA`. Hence hierarchical objects can be represented.

In terms of implementation, the core is in C++, with Python bindings that mirror the C++ plus some extensions. All objects that can be serialized to/from `.otio` files inherit from a `SerializableObject`. (De)serialization makes heavy use of an `any` data structure for keys/values and an `AnyDictionary` container.

A `TypeRegistry` singleton is maintained, which both Python and C++ plugins can register with using `register_type`. This registers the schema name/version and a factory function (`std::function`).

The default parsing behaviour of a `SerializableObject` is to dump all properties to a  `_dynamic_fields` `AnyDictionary` . 

In C++, subclasses of `SerializableObject` (including plugins) override `read_from` to parse specific properties into member variables, before passing along what remains to the base class. This means that only unknown properties get added to `_dynamic_fields`.

Python plugins are registered using an `@core.register_type` class decorator that takes a `_serializable_label` as the schema identifier/version. The C++ backing uses the default behaviour of letting all properties fall through to `_dynamic_fields`. The pure-Python extensions then add `@property` wrappers that read/write `_dynamic_fields`.

The `TypeRegistry` also holds optional upgrade functions, to be used to pre-process the dictionary read from a `.otio` for a given `OTIO_SCHEMA`  to make it compatible with the latest version.

During serialisation, a unique string ID is generated for each object, which is kept in a map for use in preventing infinite recursion due to circular references. By default this means throwing an exception. With the compiler definition `OTIO_INSTANCING_SUPPORT`, the ID is instead serialised as a `OTIO_REF_ID ` property, and circular references are supported by replacing already-serialised objects with the ID. 
