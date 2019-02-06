#### Example of ADAT_map.json:

```javascript
{
  "annotations": [
    {
      "name": "RequestMapping",
      "attributes": [
        {
          "name": "value",
          "value": "\"/ex/foos\"",
          "asSingle": "true"
        },
        {
          "name": "method",
          "value": "RequestMethod.POST"
        },
        {
          "name": "headers",
          "value": "{\"key1=val1\", \"key2=val2\"}"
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

**attributes**: List of attributes.

[each attribute]

**name**: Name of the attribute.

**value**: Value of the attribute.

**asSingle**: If the attribute can be placed only with value. Can be "true" or "false". Example: instead *age = 5*, maybe the attribute age can be placed as *5*. Optional.