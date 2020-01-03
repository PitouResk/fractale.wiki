### Models

```javascript
const Metadata = Fractale.create("Metadata", {
    metadata: "Fractale.with({\"key\":\"String\",\"data\":\"Fractale.with({\\\"key\\\":\\\"String\\\",\\\"value\\\":\\\"undefined\\\"}, {\\\"default\\\":{}})\"}, {\"default\":{\"data\":{}}})"
});
```

### Run

```javascript
const { Metadata } = module.exports.get();
const instance = new Metadata({
    metadata: { key: 'Foo', data: { key: 'Bar', value: 12 } }
});

_.test(instance.metadata.key, 'Foo', 'Error on metadata accessor');

const metadata = instance.metadata;
metadata.key = 'decomposition';

_.test(instance.metadata.key, 'decomposition', 'Error on metadata accessor with decomposition');

instance.metadata.key = 'dot';
_.test(instance.metadata.key, 'dot', 'Error on metadata accessor with dot');

instance.metadata = { key: 'assign' };
_.test(instance.metadata.key, 'assign', 'Error on metadata accessor with assign');
_.test(instance.metadata.data.key, 'Bar', 'Error on metadata accessor with assign');

instance.metadata = { data: { key: 'after', value: 13 } };
_.test(instance.metadata.key, 'assign', 'Error on metadata accessor with bracket');
_.test(instance.metadata.data.key, 'after', 'Error on metadata accessor with bracket');
_.test(instance.metadata.data.value, 13, 'Error on metadata accessor with bracket');

resolve(instance);
```

### Results

```json
{
    "uuid": "8c6c9212-bea3-4285-a6eb-b249167b368a",
    "metadata": {
        "uuid": "d28096e6-1e19-48a7-a76e-f7b06163500e",
        "key": "assign",
        "data": {
            "uuid": "5f044346-f419-40e6-93d3-83f108e81e44",
            "key": "after",
            "value": 13
        }
    }
}
```