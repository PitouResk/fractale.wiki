### Models

```javascript
const Inception_Parent = Fractale.create("Inception_Parent", {
    value: String
});

const Inception_Child = Fractale.create("Inception_Child", {
    parent: Inception_Parent,
    value: String
});
```

### Run

```javascript
const { Inception_Child } = module.exports.get();
const child = new Inception_Child({
    parent: { value: 'foo' },
    value: 'bar',
});

_.test(child.parent.value, 'foo', 'Error on inception setter with dot');

const parent = child.parent;
const value = 'hello world';
parent.value = value;
_.test(child.parent.value, value, 'Error on inception setter with dot');

child.parent.value = 'foo';
_.test(child.parent.value, 'foo', 'Error on deep setter with dot');

resolve(child);
```

### Results

```json
{
    "uuid": "82fa6910-3e91-4eee-bf3a-f5b44e0ecc1a",
    "parent": {
        "uuid": "f302a5b0-c567-4305-b0a9-c20cfe24b973",
        "value": "foo"
    },
    "value": "bar"
}
```