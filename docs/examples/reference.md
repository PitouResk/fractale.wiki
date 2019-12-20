### Models

```javascript
const Self = Fractale.create("Self", {
    self: Self,
    value: String
});
```

### Run

```javascript
const { Self } = module.exports.get();
const instance_1 = new Self({ value: 'foo' });
const instance_2 = new Self({ self: { self: instance_1, value: 'bar' }, value: 'hello' });

_.test(instance_1.value, 'foo', 'Error on deep accessor variable name');
_.test(instance_2.self.value, 'bar', 'Error on self-reference accessor');
_.test(instance_2.self.self.value, 'foo', 'Error on double self-reference accessor');
_.test(instance_2.self.self.self, undefined, 'Error infinite self-reference accessor');

resolve(instance_2);
```

### Results

```json
{
    "uuid": "3d70b53d-a4ef-4163-97fa-d6390e2d974c",
    "self": {
        "uuid": "ded97b50-dba5-4728-af5b-e4d790678920",
        "self": {
            "uuid": "e7267bee-5f82-4a48-ae6d-dd71d60f060b",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```