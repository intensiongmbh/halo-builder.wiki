A Link describes a relationship to another HALO document and is described by the following attributes:

**name** The unique name of the link object. This attribute is REQUIRED.

**href** Contains the URL of the link. This attribute is REQUIRED.

**title** Contains a multilingual representation of the link, as described in [chapter 2](https://github.com/ingokuba/halo-builder/wiki#2-multilingualism). This attribute is OPTIONAL.

**templates** Contains [templates](https://github.com/ingokuba/halo-builder/wiki/Template) that describe the available actions including the HTTP method, media type, and the data required for them.  This is attribute is REQUIRED and MUST contain at least one element.

```
"links": [
  {
    "name": "self",
    "href": "http://api.example.org/",
    "templates": [...]
  },
  {
    "name": "persons",
    "href": "http://api.example.org/persons",
    "title": {
      "en": "Persons",
      "de": "Personen"
    },
    "templates": [...]
  }
]
```