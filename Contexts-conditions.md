Example of ADA_contexts.json:

```json
[
  {
    "annotation": "full string of annotation",
    "conditions": {
      "target": [
        {
          "contextType": "METHOD",
          "type": "void",
          "accessModifier": "public",
          "annotations": ["full string"],
          "params": [
            {"type": "int", "annotations": ["full string", "full string"]},
            {"type": "String"}
          ]
        }
      ],
      "parent": [],
      "child": []
    }
  }
]
```