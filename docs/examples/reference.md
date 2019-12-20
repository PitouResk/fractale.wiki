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
    "uuid": "1d0cdc44-baf6-4bd7-a76a-44efff5d187e",
    "self": {
        "uuid": "8b9df65e-91c2-4049-adc4-7403b3e959b0",
        "self": {
            "uuid": "146332e6-99ad-4f0b-9403-c0dd281a8b9d",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```