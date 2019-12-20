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
    "uuid": "76c866a6-946c-4448-bae7-93e4995a9beb",
    "self": {
        "uuid": "76eda6df-b818-4c60-9750-3429ea5d5bfe",
        "self": {
            "uuid": "261cd14d-df68-40b4-b9ce-3d02ca6ea9e8",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```