### Table of Contents
1. DBAL overview
2. Supported serialization formats
3. Supported Types
    1. Scalars
    2. Composites
    3. Collections
4. The (De)Serialization Process
    1. Formatting Classes, Scalars, and Collections	
    2. 	Establishing a SimplTypesScope  
    3.  The Deserialization Hook Strategy

### DBAL overview	
		
### Supported serialization formats
- JSON
- XML
	
### Supported Types
#### Scalars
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
- Classes
			
#### Collections
- Arraylist (default Collection)
- Hashmap	(default Map)
- HashmapArrayList
- Scope

### The (De) Serialization Process
		
#### Format Classes, Collections, and Scalar Types
- Annotate with DBAL
- If a class, make certain it has a public parameter-less constructor

		
#### Establishing SimplTypesScope
- Required for deserialization
- List of all classes in the scope that need to be considered

#### Deserialization Hook Strategy

[id]: http://example.com/ "Optional Title Here"