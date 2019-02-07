#### Example of RPA_map.json:

```javascript
{
  "annotations": [
    {
      "name": "Autowired",
      "replacements": ["@a", "@b(1)", "@c(name=\"aaa\")"]
    },
    {
      "name": "Qualifier",
      "replacements": ["@rrrr"]
    }
  ]
}
```

#### Fields

[root]

**annotations**: List of annotations.

[each annotation]

**name**: Name of the annotation, without `@` and `()`.

**replacements**: List of annotation replacements. Each replacement is a full string of the annotation, with `@` and attributes (if any).