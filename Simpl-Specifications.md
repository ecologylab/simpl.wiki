### Table of Contents
1. [DBAL overview][dbal]
2. [Supported serialization formats][supported_serialization_formats]
3. [Supported Types][supported_types]
    1. [Scalars][scalars]
    2. [Composites[composites]
    3. [Collections][collections]
4. [The (De)Serialization Process][de_serialization_process]
    1. [Formatting Classes, Scalars, and Collections][]
    2. 	Establishing a SimplTypesScope][]  
    3.  The Deserialization Hook Strategy][]

### DBAL overview	
		
### Supported serialization formats
- JSON
- XML
	
### [Supported Types][]
#### [Scalars][]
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
		
#### [Composites][]
- Classes
			
#### [Collections][]
- Arraylist (default Collection)
- Hashmap	(default Map)
- HashmapArrayList
- Scope

### [The (De) Serialization Process][]
		
#### [Format Classes, Collections, and Scalar Types][]
- Annotate with DBAL
- If a class, make certain it has a public parameter-less constructor

		
#### [Establishing SimplTypesScope][]
- Required for deserialization
- List of all classes in the scope that need to be considered

#### [Deserialization Hook Strategy][]

[dbal]: https://github.com/ecologylab/simpl/wiki/Simpl-Specifications#dbal-overview "DBAL Overview"
[]
[]
[]
[]