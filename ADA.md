#### Example of ADA_contexts.json:

```javascript
{
  "annotations": [
    {
      "name": "@RequestMapping(\"foo/ada\")",
      "conditions": [
        {
          "isTarget": "true",
          "contextType": "METHOD",
          "return": "String"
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

**name**: Name of the annotation.

**conditions**: List of conditions to insert that annotation.

[each condition]

**isTarget**: 