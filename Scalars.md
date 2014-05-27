===Basics: Scalars, Composites, and Collections===

; Scalar: A field for that accepts a scalar value. It contains the following attributes.
: ''name'' -  A unique (within the object) name for the field.
: ''scalar_type'' - usually of type "String", this determines the type of data. "Int" and "ParsedURL" are also available as types.
: ''comment'' - A helpful comment.

''Example:''
```xml
<scalar name="title" scalar_type="String" comment="The document name"/>
```
; Composite: A composite represents a single element defined by a metadata wrapper.
: ''name'' - A unique (within the object) name for the field.
: ''type'' - The type of the field, defined by a wrapper.  
: ''comment'' - A helpful comment. This attribute is not required.


''Example:''
```xml
<composite name="related_page" type="compound_document" comment="A related web page">
  <scalar name="title"/>
  <scalar name="location"/>
</composite>
```

; Collection: A collection of multiple elements, either scalar or composite
: ''name'' - A unique (within the object) name for the field.
: ''child_type'' - The type of composites contained within the collection.
: ''child_scalar_type'' - The type of scalars contained within the collection. 
: ''comment'' - A helpful comment.  This attribute is not required.

''Example:''
```xml
<collection name="related_pages" child_type="compound_document" comment="A related web page">
  <scalar name="title"/>
  <scalar name="location"/>
</composite>
```