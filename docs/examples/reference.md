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
    "uuid": "16906ec6-fe6c-4680-81da-6e0135d6c39a",
    "self": {
        "uuid": "dd5d1ce8-1806-48bc-9dff-7106683bdda1",
        "self": {
            "uuid": "d3d4074c-97c2-43ab-ae60-1aa1ea534ffe",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```