Overview
===
This tutorial will guide you through the entirety of S.IM.PL at a very high level. It will start with a humble data class and will cover annotating and describing the class. Once that is done, it will discuss how to serialize the class to different formats. Finally, it will cover how to deserialize S.IM.PL data. 

A Book Data Type
===

Let's suppose that we have a very basic type that represents a book. In Java, we may represent this type like so:
```java
package simpl.tutorials.java;
 
public class Book {
 
	String title; 
	
	String authorName;
	
	Integer bookID;
	
/** Getters and setters elided for brevity ** /
}
```

In order for S.IM.PL to support data types, they must be annotated with DBAL annotations. DBAL stands for "Data Binding Annotation Language" DBAL annotations cover a wide array of different data binding scenarios, such as collections, composites, scalars, tag name overrides, and more. 

In general, you probably won't have to use everything that DBAL supports. The most common annotations are as follows: 
```java
// Field level annotations:
@simpl_scalar // For scalar types; such as Integers, Strings, etc.
@simpl_composite // For composite types; other objects that are S.IM.PL types! (Supports cycles, graphs, and references)
@simpl_collection // For collections, such as Lists or Sets
@simpl_map // For maps
@simpl_tag("some_tag_name") // Overrides the tag/name binding for a field or class.
@simpl_other_tags({"Other", "tag", "names"}) // Adds additional tag/name bindings for a field or class; handy for supporting old formats. 

// Class level annotations:
@simpl_inherit // Determines that a Simpl Object should inherit S.IM.PL type information from its superclass
```

To make a class S.IM.PL serializable, we must: 
1. Annotate our fields with DBAL annotations appropriately
2. Make sure that the class has a public, parameter-less constructor 
3. Initialize default values for fields which are defined as interfaces in the public, parameter-less constructor. (Lists, other composite types, etc) 
 
Our correctly annotated Book class may look as follows: 

```java
package simpl.translators.java;
 
import ecologylab.serialization.annotations.simpl_scalar;
public class Book
{
        @simpl_scalar
	private String title;
	
	@simpl_scalar
	private String authorName;
	
	@simpl_scalar("book_number")
        // We're going to map bookID to "book_number"
        // These sorts of mappings can be handy, especially for handling old/pre-existing data schemas.
        // @simpl_other_tags() is also a great tool for this  
	private Integer bookID;

	public Book()
	{
            /** If we had a field like:
              @simpl_collection private List<Integer> myList;
                We would initialize it here like so: */
             // myList = new ArrayList<Integer>();
             // To select our default implementation behind the interface. 
             // In this case, we don't have to initialize anything! 
	}
   
/** Getters and setters elided for brevity */ 
}
```

Describing a Book
===
S.IM.PL's "cross-language type system" helps make mappings between different languages onto one common set of types. (For more on the Cross-Language Type System and how it maps between languages, see some additional tutorials.) We call the representations of type information in S.IM.PL "Descriptions," because they _describe_ all of the relevant type information for data objects. 

Descriptions are similar to classes such as Java's `Class` and `Field` or C#'s `Type` and `FieldInfo`. (In fact, in C# and Java, descriptions are often simply derived from these types). The crucial difference is that descriptions can be serialized from language to language and that descriptions contain all of the relevant type information needed to map data across programming languages. 

You can obtain ClassDescriptors (which describe all of the fields and aspects of a given class) with the following code: 
```java
ClassDescriptor book_descriptor = ClassDescriptors.getClassDescriptor(Book.class); 
```

As an exercise, try getting a class descriptor and looking at the sorts of data they contain! 

Descriptors are a core feature of S.IM.PL: They guide the serialization and deserialization process and enable translations of object representations across languages. Remembering this while working with (or even reimplementing) S.IM.PL will prove immensely helpful. 

Serializing a Book
===
We can serialize a book object in as many different formats as are supported by our S.IM.PL implementation. 

Suppose we have an instance of a book object, initialized below: 

```java
	Book abook = new Book();
	// Here's an instance of our type to serialize. 
	
	abook.setAuthorName("Michael Feathers");
	abook.setBookId(1337);
	abook.setTitle("Working Effectively with Legacy Code");
	// S.IM.PL serialized objects don't have to be JavaBeans;
	// They can just be POJO's too! 
```

To S.IM.PL serialize this object, we simply call `SimplTypesScope.serialize()`! 

To serialize to JSON:
```java
        // Serialize to JSON
	String jsonResult = SimplTypesScope.serialize(abook, StringFormat.JSON).toString();
```

or, XML:
```java
        // Serialize to XML
	// (Just change the StringFormat parameter!) 
	String xmlResult = SimplTypesScope.serialize(abook, StringFormat.XML).toString();
```

As you may notice, all we changed was the StringFormat to change the format of serialization. There are a large number of ways that we can serialize objects... We can serialize them to a file, an output stream, and appendable, etc. This is the simplest! 

Our serialized representations for the book would look like the following: 
JSON:
```json
{"book":{"title":"Working Effectively with Legacy Code","author_name":"Michael Feathers","book_number":"1337"}}
```
XML:
```xml
<book title="Working Effectively with Legacy Code" author_name="Michael Feathers" book_number="1337"/>
```

(You'll notice that in both of the formats, the bookID value is stored in the attribute `book_number`, as dictated by the `@simpl_tag("book_number")` annotation added to the bookID field.)

Now that we've serialized some data... how can we go about deserializing it? 

Deserializing a Book
===

