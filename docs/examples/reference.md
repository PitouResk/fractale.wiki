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
    "uuid": "06320d62-e7fc-4446-9a1d-9106959aa145",
    "self": {
        "uuid": "2a8dc682-89f8-46bf-bf8d-9076c3ba8c0e",
        "self": {
            "uuid": "8cc57cf7-ae7c-402e-b8d1-4b9588f10716",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```