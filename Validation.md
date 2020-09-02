This element describes restrictions for attributes. It is described by the following attributes:

**name**
Technical name for the identification of the check, by which a client can decide how to interpret the validation. This attribute is REQUIRED.

**value**
Variable validation value, which can be a number or a character string, for example, depending on the type of check. The client has to know how to use it. This attribute is REQUIRED.

**message**
Contains a multilingual representation of a message, as described in [chapter 2](https://github.com/ingokuba/halo-builder/wiki#2-multilingualism). This message SHOULD be displayed in the UI if the check of the attribute value fails. This is an OPTIONAL attribute.

```json
{
    "name": "maxLength",
    "value": 10,
    "value": {
        "de": "Name darf maximal 10 Zeichen lang sein.",
        "en": "Maximum length for name is 10."
    }
}
```
