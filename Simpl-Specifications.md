Table of Contents
		
	DBAL overview	
		
	Supported serialization languages:
		- JSON
		- XML
	
	Supported Types:
		Scalars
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
			
		Composites
			- Classes
			
		Collections
			- Arraylist (default Collection)
			- Hashmap	(default Map)
			- HashmapArrayList
			- Scope
	
	How to (de)Serialize
		
		Specify serialization language
		
		Format Classes, Collections, and Scalar Types
			- Annotate with DBAL
			- If a class, make certain it has a public parameter-less constructor
			- 
		
		SimplTypesScope s
			- Required for deserialization
			- List of all classes in the scope that need to be considered
			- 