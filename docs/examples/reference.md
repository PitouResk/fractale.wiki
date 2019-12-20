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
    "uuid": "3b2d0b74-da14-44c1-8d9d-74f488d94000",
    "self": {
        "uuid": "ff795e69-2a52-4f82-8c31-6cdfaaf04fe4",
        "self": {
            "uuid": "cb08615a-301d-427d-ac88-469ce24d922c",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```