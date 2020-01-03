### Models

```javascript
const ModelWithRegExpAsKey = Fractale.create("ModelWithRegExpAsKey", {
    "/item_\\d+/i": String
});
```

### Run

```javascript
const { ModelWithRegExpAsKey } = module.exports.get();
const instance = new ModelWithRegExpAsKey({
    item_1: 'Foo',
    item_2: 'Bar',
});

_.test(instance.item_1, 'Foo', 'Error on regexp key accessor with type string');
_.test(instance.item_2, 'Bar', 'Error on regexp key accessor with type string');

resolve(instance);
```

### Results

```json
{
    "uuid": "226cf794-6d55-4e65-818f-4a27bfc5dff0",
    "item_1": "Foo",
    "item_2": "Bar"
}
```