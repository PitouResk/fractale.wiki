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
    "uuid": "ee3399a4-4fbb-433a-99d0-d3b4b9c934f0",
    "self": {
        "uuid": "4469402c-ff09-4d4e-a1c8-3b0dd68860a8",
        "self": {
            "uuid": "11c3013e-2882-499f-83a9-7e232d2ad3df",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```