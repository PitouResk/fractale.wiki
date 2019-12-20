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
    "uuid": "8da6c47c-c15b-443d-aa02-a9f6a9ee6754",
    "self": {
        "uuid": "7bc1c814-5c0a-44f9-98bb-3e80080e2435",
        "self": {
            "uuid": "52e26921-34d2-4425-a65a-38cd01871734",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```