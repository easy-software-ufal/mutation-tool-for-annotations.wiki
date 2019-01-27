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

### Example of RPA_map.json:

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

### Example of import_map.json:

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