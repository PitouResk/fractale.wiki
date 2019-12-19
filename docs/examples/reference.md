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
    "uuid": "1efabbda-3307-4dd9-bef7-b9dcf8372876",
    "self": {
        "uuid": "2c1d4ec5-6ca2-4f17-b58f-538683253345",
        "self": {
            "uuid": "ce0154e0-625a-463d-ab41-e85334951da8",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```