#### Example of RPAT_map.json:

```javascript
{
  "annotations": [
    {
      "name": "RequestMapping",
      "attributes": [
        {
          "name": "value",
          "replacements": [
            {
              "name": "method",
              "value": "GET"
            }
          ]
        },
        {
          "name": "",
          "replacements": [
            {
              "name": "headers",
              "value": "{\"key1=2\"}"
            }
          ]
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

**attributes**: List of attributes.

[each attribute]

**name**: Name of the attribute. Can be empty (it denotes default attributes).

**replacements**: List of replacements.

[each replacement]

**name**: Name of the substitute attribute.

**value**: Value of the substitute attribute.