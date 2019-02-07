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

**isTarget**: set if this condition affects the target who will receive the annotation.

**contextType**: set the contextType of the current target. Can be: CLASS, METHOD, FIELD, PARAMETER.

**return**: set return type. Can be any type of Java language. Examples: int, String, String[], float, etc. Only for methods.

**type**: set type. Can be any type of Java language. Examples: int, String, String[], float, etc. Only for Parameters and Fields.

