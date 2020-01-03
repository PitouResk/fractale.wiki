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
    "uuid": "3a41bb51-497d-482d-8f39-8b904ef6e4c7",
    "parent": {
        "uuid": "51a5411b-8a47-4379-922e-589f4c290f61",
        "value": "foo"
    },
    "value": "bar"
}
```