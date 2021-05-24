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
def items_setLast(x,label):
   x[label][ len(x[label]) - 1 ]['last'] = True
   return x

model = {
"items": [
    {"name": "red"},
    {"name": "green"},
    {"name": "blue"}
  ]
}

model = items_setLast(model,'items')
model
```

