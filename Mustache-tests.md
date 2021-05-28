Mustache Python

## Controlling lists

To obtain lists with separators as:
```mustache
{{#items}}
    {{name}}{{^last}}, {{/last}}
{{/items}}
```
Use [this solution](https://stackoverflow.com/a/7591866/287948) to set the `last` one:

```python
def ms_items_setLast(x,lstLabel='last'):
   x[ len(x) - 1 ][lstLabel] = True

model = {
"items": [
    {"name": "red"},
    {"name": "green"},
    {"name": "blue"}
  ]
}
items= [
    {"name": "red"},
    {"name": "green"},
    {"name": "blue"}
]
ms_items_setLast(model['items'])
ms_items_setLast(items)
model
items
```

