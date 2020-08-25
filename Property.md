This element describes attributes of a resource and contains data type or restrictions for example. It is described by the following attributes:

**name**
Name of the attribute, which is unique per template. This attribute is REQUIRED.

**value**
Attribute value of the data, which is displayed differently depending on the data type of the attribute. This is an OPTIONAL attribute.

**type**
Describes the data type of the attribute. Possible values are `STRING`, `BOOLEAN`, `INTEGER`, `FLOAT`, `DATE` or `OBJECT`. This is an OPTIONAL attribute. If it is missing, the type `STRING` SHOULD be assumed.

**multivalued**
Boolean flag, which determines whether the attribute is single- or multi-valued. This is an OPTIONAL attribute. If it is missing, the value SHOULD be interpreted as **`false`**.

**regex**
Regular expression that restricts the value of the attribute. This is an OPTIONAL attribute. If the attribute is of type `DATE`, the expression SHOULD be present and interpreted as a date format according to [[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)].

**required**
Boolean flag, which determines whether the attribute is required and thus must always be sent with the call. This is an OPTIONAL attribute. If it is missing, the value SHOULD be interpreted as **`false`**.

**readOnly**
Boolean flag, which determines whether the attribute is read-only and therefore should not be editable in the user interface. This is an OPTIONAL attribute. If it is missing, the value SHOULD be interpreted as **`false`**.

**title**
Contains a multilingual representation of the attribute, as described in [chapter 2](https://github.com/ingokuba/halo-builder/wiki#2-multilingualism). This is an OPTIONAL attribute.

**properties**
Describes the structure of the complex attribute if it is of type `OBJECT` and is only REQUIRED in this case. It MUST contain at least one element which is also of the type [_Property_](https://github.com/ingokuba/halo-builder/wiki/Property).

**link**
Describes the actions on the complex attribute if it is of type `OBJECT`. This is an OPTIONAL attribute and is of type [_Link_](https://github.com/ingokuba/halo-builder/wiki/Link). If this attribute is missing, it SHOULD be assumed that the object is created when the resource is saved. If a template with the _GET_ method is available, it SHOULD be assumed that the object can be searched for with the specified properties. If a template with the _POST_ method is present, it SHOULD be assumed that the object can be created with the given properties.

```
"properties": [
    {
        "name": "fullName",
        "required": true,
        "title": {
            "en": "Full name of the person",
            "de": "Voller Name der Person"
        }
    },
    {
        "name": "supervisor",
        "type": "OBJECT",
        "link": {...}
    }
]
```