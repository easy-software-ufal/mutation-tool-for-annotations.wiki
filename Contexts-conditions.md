### Example of ADA_contexts.json:

```javascript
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
      "others": []
    }
  }
]
```

### Example of SWTG_map.json:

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
