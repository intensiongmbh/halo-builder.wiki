Describes a success or error message. In case of an error, this element can also contain the attribute responsible for the error.

**name**
Technical name of the message. This attribute is REQUIRED.

**property**
Name of the attribute that caused the error. This is an OPTIONAL attribute. In case of an error this attribute MAY be set.

**value**
Contains a multilingual representation of the message, as described in [chapter 2](https://github.com/ingokuba/halo-builder/wiki#2-multilingualism). This attribute is OPTIONAL.

```json
{
    "name": "Application.technicalName.NotNull",
    "property": "technicalName",
    "value": {
        "de": "Technischer Name ist Pflicht.",
        "en": "Technical name is not nullable."
    }
}
```