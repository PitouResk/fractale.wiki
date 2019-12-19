### Models

```javascript
const Form_Parent = Fractale.create("Form_Parent", {
    value: String
});

const Form_Child = Fractale.create("Form_Child", {
    parent: Form_Parent,
    value: String
});
```

### Run

```javascript
const { Form_Parent, Form_Child } = module.exports.get();
const parent = new Form_Parent({ value: 'foo' });
const child = new Form_Child({ parent: parent.uuid, value: 'bar' });

_.test(child.value, 'bar', 'Error on form setter');
_.test(child.parent.value, 'foo', 'Error on form setter');

resolve(child);
```

### Results

```json
{
    "uuid": "c3d7100c-a0ab-4f4e-8ce2-9345e2fe1813",
    "parent": {
        "uuid": "aed8750c-92a6-4d74-9fdf-94afaeaa0119",
        "value": "foo"
    },
    "value": "bar"
}
```