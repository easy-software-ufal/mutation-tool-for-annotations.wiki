#### Example of SWTG_map.json:

```javascript
{
  "annotations": [
    {
      "name":"Autowired",
      "insertionPoints": ["PROPERTY", "METHOD"]
    },
    {
      "name": "RequestMapping",
      "insertionPoints": ["CLASS", "METHOD"]
    }
  ]
}
```

#### Fields

[root]

**annotations**: List of annotations.

[each annotation]

**name**: Name of the annotation, without `@` and `()`.

**insertionPoints**: List of insertion points. Each insertion point is one of the following target strings: "CLASS", "METHOD", "PROPERTY", "PARAMETER".