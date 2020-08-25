This element describes attributes of a resource and contains data type or restrictions for example. It is described by the following attributes:

**name**
Name of the attribute, which is unique per template. This attribute is REQUIRED.

**value**
Attribute value of the data, which is displayed differently depending on the data type of the attribute. This is an OPTIONAL attribute.

**type**
Describes the data type of the attribute. Possible values are `STRING`, `BOOLEAN`, `INTEGER`, `FLOAT`, `DATE` or `OBJECT`. This is an OPTIONAL attribute. If it is missing, the type `STRING` SHOULD be assumed.

**multivalued**
Boolean flag, which determines whether the attribute is single- or multi-valued. This is an OPTIONAL attribute. If it is missing, the value SHOULD be interpreted as **`false`**.