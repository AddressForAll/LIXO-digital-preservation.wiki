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
def items_setLast(x,label=''):
   if label=='':
      x[ len(x) - 1 ]['last'] = True
   else:
      x[label][ len(x[label]) - 1 ]['last'] = True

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
items_setLast(model,'items')
items_setLast(items)
model
items
```

