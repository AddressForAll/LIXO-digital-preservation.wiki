Mustache Python

## Controlling lists

To obtain lists with separators as:
```mustache
{{#items}}
    {{name}}{{^last}}, {{/last}}
{{/items}}
```
Use [this solution](https://stackoverflow.com/a/7591866/287948) to set the `last` one:

```python3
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
Complete prepare:
```python3
def ms_items_setLast(x,lstLabel='last'):
   x[ len(x) - 1 ][lstLabel] = True

def load_data(file, loaderName='SafeLoader'):
    if loaderName=='csv':
      print("em construcao CSV")
    else:
      try:
        import yaml
        loader = getattr(yaml, loaderName)  # not tested
        return yaml.load(file, Loader=loader)  # not tested
      except ImportError:
        import json
        return json.load(file)

a_yaml_file = open('./make_conf.yaml')
i = load_data(a_yaml_file)
ms_items_setLast(i['files'])

import chevron
rr = chevron.render('{{#files}}{{p}}.{{name}}{{^last}}, {{/last}}{{/files}}',i)
print(rr)
```


