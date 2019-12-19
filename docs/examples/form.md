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
    "uuid": "62204fd0-f89f-47e7-9055-06ba8b91ffbf",
    "parent": {
        "uuid": "7d170b5d-9c69-4610-a5c6-a4e5053afed7",
        "value": "foo"
    },
    "value": "bar"
}
```