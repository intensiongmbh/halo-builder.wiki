This element describes the available actions for a link, including the HTTP method, media type and arguments for it. It is described by the following attributes:

**name**
Technical name of the action, which can be used by the client to specify a logo for the action, for example. This attribute is REQUIRED.

**method**
The HTTP method to use for the call, defined in [[RFC2616](https://tools.ietf.org/html/rfc2616)]. This attribute is REQUIRED.

**contentType**
Media type of the object that is sent with the call, which is an OPTIONAL attribute. If this attribute is not available, the media type "application/json" SHOULD be assumed.

**query**
Boolean flag, which determines whether the object described in properties should be passed in path parameters (**`true`**) or in the body of the HTTP call (**`false`**/**`null`**). This is an OPTIONAL attribute. If it is missing, the value SHOULD be interpreted as **`false`**.

**title**
Contains a multilingual representation of the template, as described in [chapter 2](https://github.com/ingokuba/halo-builder/wiki#2-multilingualism). This is an OPTIONAL attribute.

**properties**
List of descriptions for the attributes of the object that is sent with the call. This is attribute is REQUIRED and MUST contain at least one element. The elements are of type [Property](https://github.com/ingokuba/halo-builder/wiki/Property).

```
{
  "method": "PUT",
  "name": "edit",
  "contentType": "application/halo+json",
  "title": {
    "en": "Update",
    "de": "Speichern"
  },
  "properties": [...]
}
```