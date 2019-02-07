#### Example of RPAV_map.json:

```javascript
{
  "annotations": [
    {
      "name": "RequestMapping",
      "attributes": [
        {
          "name": "value",
          "values": ["\"aaaa\"", "\"bbbb\"", "\"cccc\""]
        },
        {
          "name": "",
          "values": ["\"aaaa\"", "\"bbbb\"", "\"cccc\""]
        }
      ]
    }
  ]
}
```

#### Fields

[root]

**annotations**: List of annotations.

[each annotation]

**name**: Name of the annotation, without `@` and `()`.

**attributes**: List of attributes of the annotation.

[each attribute]

**name**: Name of the attribute. Can be empty (to denote default attributes).

**values**: Possible values.