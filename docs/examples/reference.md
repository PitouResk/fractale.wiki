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
    "uuid": "1fc1cb6e-975c-44fe-a6c3-ddb920b41326",
    "self": {
        "uuid": "adbce841-a829-48f2-9d4d-e1b574270c4e",
        "self": {
            "uuid": "3ea1b367-efe7-4a50-b6c2-1ddc1b8c78c6",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```