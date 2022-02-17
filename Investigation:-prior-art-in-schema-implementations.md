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

## USD's usdGenSchema

### Summary

`usdGenSchema` generates C++ code and metadata sidecar files from a `.usda` file. The C++ code includes Python bindings.  Of interest is how metadata JSON files are used to establish dependencies on other plugins.

### Details

[USD schemas](https://graphics.pixar.com/usd/release/api/_usd__page__generating_schemas.html) enforce constraints on the otherwise fairly unrestricted USD scene graph, e.g. to ensure attributes are authored correctly.

Schemas present a object oriented-like class hierarchy, with concepts mirroring abstract bases and mixins.

`usdGenSchema` is a code generation tool that can create both C++ and Python sources for interfacing with schema-defined prims.

Schemas are broken down into two types, mirroring classes and mixins
* Typed ("isA") schema: Creates a new prim type, imparting a schema name to the prim. Without a type name this is an abstract (non-concrete) schema that can be inherited but not instantiated. With the addition of a type name, the  schema becomes concrete and can be instantiated. E.g. `class "SimplePrim" (` is non-concrete, `class ComplexPrim "ComplexPrim" (` is concrete.
* API schema: Defines a mixin schema that can be used to manage properties on existing prims. These are further broken down into
  * Non-applied: no record of the API schema is recorded in the prim, it just provides an interface to existing properties.
  * Applied: explicitly added to a prim to mixin the API schema.  Also allows for `HasAPI<MyAPISchema>()`. Optionally (controlled by the `apiSchemaType` attribute), multiple such mixins can be applied to a single prim, disambiguated by a prefix automatically added to properties.

`usdGenSchema` is a Python script that takes a `.usda` file that defines the schema and uses jinja templates to create C++ classes and their Python bindings (in C++). Build tooling is apparently not generated, so an e.g. CMake project must be set up independently. Two metadata files are also generated in addition to the C++ files, a `generatedSchema.usda` and a `pluginfo.json`.  The `generatedSchema.usda` is a stripped-down version of the input `.usda` with just the schema structure. The `pluginfo.json` details the C++ class hierarchy, as well as the plugin's name and path.

Within USD, schemas are loaded via a `UsdSchemaRegistry` singleton.  The schema files themselves are loaded into internal data structures, and the C++ plugins responsible for defining types and initialization are loaded via a `PlugRegistry` of `PlugPlugin`s. A `PlugPlugin` loads its DSO. Dependent DSOs are loaded via a lookup through the `pluginfo.json` of all discovered plugins. The JSON also provides a mapping of USD document types to C++ classes.

### Example schema file
```
#usda 1.0
(
    """ This file contains an example schemata for code generation using
        usdGenSchema.
    """
    subLayers = [
        @usd/schema.usda@
    ]
) 
over "GLOBAL" (
    customData = {
        string libraryName       = "usdSchemaExamples"
        string libraryPath       = "."
        string libraryPrefix     = "UsdSchemaExamples"
    }
) {
}

# Example Typed, Non-Concrete, IsA Schema
class "SimplePrim" (
    doc = """An example of an untyped schema prim. Note that it does not 
                    specify a typeName"""
    # IsA schemas should derive from </Typed>, which is defined in the sublayer
    # usd/lib/usd/schema.usda.
    inherits = </Typed>
    customData = {
        # Provide a different class name for the C++ and python schema classes.
        # This will be prefixed with libraryPrefix.
        # In this case, the class name becomes UsdSchemaExamplesSimple.
        string className = "Simple"
        }
    )  
{
    int intAttr = 0 (
        doc = "An integer attribute with fallback value of 0."
    )
    rel target (
        doc = """A relationship called target that could point to another prim
        or a property"""
    )
}

# Example Concrete IsA Schema
# Note that it does not specify a typeName.
class ComplexPrim "ComplexPrim" (
    doc = """An example of a untyped IsA schema prim"""
    # Inherits from </SimplePrim> defined in simple.usda.
    inherits = </SimplePrim>
    customData = {
        string className = "Complex"
    }
)  
{
    string complexString = "somethingComplex"
}

# Example Applied API Schema
class "ParamsAPI" (
    inherits = </APISchemaBase>
    customData = {
        # Must be one of 'nonApplied’, ‘singleApply’ or ‘multipleApply’.
        token apiSchemaType = "singleApply"
    }
)
{
    double params:mass (
        # Informs schema generator to create GetMassAttr() method
        # instead of GetParamsMassAttr() method
        customData = {
            string apiName = "mass"
        }
        doc = "Double value denoting mass"
    )
    double params:velocity (
        customData = {
            string apiName = "velocity"
        }
        doc = "Double value denoting velocity"
    )
    double params:volume (
        customData = {
            string apiName = "volume"
        }
        doc = "Double value denoting volume"
    )
}
```