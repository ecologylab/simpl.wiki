### Table of Contents
1. [DBAL overview][dbal]
2. [Supported serialization formats][supported_serialization_formats]
3. [Supported Types][supported_types]
    1. [Scalars][scalars]
    2. [Composites][composites]
    3. [Collections][collections]
4. [The Serialization Process][serialization_process]
    1. [Formatting Classes, Scalars, and Collections][formatting]
5. [The Deserialization Process][deserialization]
    1. [Establishing a SimplTypesScope][types_scope]  
    2. [The Deserialization Hook Strategy][deserialization_hook_strat]

### DBAL overview	
We use DBAL (or Database Annotation Language) to denote objects, fields, etc. which may be important for SIMPL to recognize. Any type which you intend to serialize or deserialize should be annotated accordingly.
		
### Supported serialization formats
Currently we fully support JSON and XML as serialization formats. We also have limited support for Bibtex.
	
### Supported Types
There are three main categories of types that we support: Scalars, Composites, and Collections.
#### Scalars
"Scalars" refer to basic and frequently used types in programming. In languages such as Java, this includes primitive data types, as well as references to them, such as the Integer class. Also in this category are a number of types that developers may find convenient. For more information on Scalars click [here][scalarinfo].

Types we support as scalars are:
- String
- String Builder
- Integer
- Reference Integer
- Long
- Reference Long
- Boolean
- Reference Boolean
- Float
- Reference Float
- Double
- Reference Double
- Short
- Reference Short
- Char
- Reference Char
- URL
- ParsedURL
- File
- Binary Data
- UUID
- Date
- Scalar Type
- Collection Type
- Pattern
- Enumerated
- Class
- Field
- Composite as Scalar

(mentioned by https:
github.com/ecologylab/simpl/blob/master/spec/scalar_types.md)
- Byte
- Image
- Color
		
#### Composites
"Composites" refers to any object that is not covered by the list of Scalar types. These are typically programmer-made classes and fields.

    [example]
			
#### Collections
"Collections" refers to any set of Scalar or Composite objects. Simpl supports monomorphic and polymorphic collections.

- Arraylist (default Collection)
- Hashmap (default Map)
- HashmapArrayList
- Scope

### The Serialization Process
		
#### Format Classes, Collections, and Scalar Types
- Annotate with DBAL
- If a class, make certain it has a public parameter-less constructor

### The Deserialization Process
	
#### Establishing SimplTypesScope
- Required for deserialization
- List of all classes in the scope that need to be considered

#### Deserialization Hook Strategy
Deserialization Hook Strategies are optional additions to the deserialization process, which execute code before, during, or after deserialization.

[dbal]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#dbal-overview "DBAL Overview"
[supported_serialization_formats]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#supported-serialization-formats
[supported_types]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#supported-types
[scalars]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#scalars
[composites]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#composites
[collections]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#collections
[serialization_process]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#the-serialization-process
[formatting]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#format-classes-collections-and-scalar-types
[types_scope]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#establishing-simpltypesscope
[deserialization_hook_strat]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#deserialization-hook-strategy
[deserialization]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#the-deserialization-process
[scalarinfo]: https://github.com/ecologylab/simpl/blob/master/spec/scalar_types.md