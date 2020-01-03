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
    "uuid": "4ae0cdf5-4ff6-47f8-81cd-76174a18023e",
    "self": {
        "uuid": "208d3032-cb57-47b7-ab9b-fbaad1bf4280",
        "self": {
            "uuid": "e5e6c8a4-13c9-46e9-9df1-3a1998ad1829",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```