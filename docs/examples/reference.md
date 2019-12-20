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
    "uuid": "461bf06b-6ee3-4ece-b1bd-fddaa1a5c206",
    "self": {
        "uuid": "38f1d279-1329-46c5-ac16-cc7c58fce08b",
        "self": {
            "uuid": "ba005ff3-0955-4502-b8fd-4b0ebc15db85",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```