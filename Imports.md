#### Example of import_map.json:

```javascript
{
  "imports": [
    {
      "name": "a",
      "import": "mutationtool.test.annotation.a"
    },
    {
      "name": "b",
      "import": "mutationtool.test.annotation.b"
    },
    {
      "name": "c",
      "import": "mutationtool.test.annotation.c"
    },
    {
      "name": "rrrr",
      "import": "mutationtool.test.annotation.rrrr"
    }
  ]
}
```

#### Fields:

**name**: Name of the annotation, whats means the annotation string without the `@` symbol and parenthesis. Example: for `@RequestMapping("foo")` annotation, the name is *RequestMapping*

**import**: The package of the annotation, with his name at the end.