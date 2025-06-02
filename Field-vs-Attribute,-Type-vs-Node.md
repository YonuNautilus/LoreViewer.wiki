There are (as of v0.3) four basic conceptual object types. Naming of these types may differ between the definitions and the actual representation of that data object.

| Definition Name | Data Name | Description |
| --------------- | --------- | ----------- |
| Field | Attribute | Fields are like box for a description without a value. The Attribute is the actual value of that field |
| Type | Node | Type is the name for definitions of objects, containing nested types, collections, and Fields. A Node is a representation of data of a specific *type*, containing other the attributes for its fields, nested nodes, and collections. |
| Collection | Collection | Same name for a simple concept. A collection definition defines what is contained within (either nodes of specific types or collections containing specific types/other collections |
| Section | Section | Again, straightforward. A section definition only defines its name and any nested sections |