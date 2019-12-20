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
    "uuid": "2516a464-f689-442e-a920-6d7dbdbb5de2",
    "self": {
        "uuid": "570f1f85-c6dc-4f89-a0e0-4a2a2498aef4",
        "self": {
            "uuid": "a06e00eb-5185-4310-a331-a82ff0c0254f",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```