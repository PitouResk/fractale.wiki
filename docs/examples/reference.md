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
    "uuid": "36a0a448-8fe2-4845-b2c3-d7eca4b8e125",
    "self": {
        "uuid": "78cd540b-326e-490d-8b07-61ad3432adfc",
        "self": {
            "uuid": "a956e084-480f-4663-9055-ce4a1ecd47ef",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```