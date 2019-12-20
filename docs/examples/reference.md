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
    "uuid": "d1f4433f-f510-40d7-b351-97732303729e",
    "self": {
        "uuid": "acc2dd3d-c742-4ad5-9250-9f4e0caae1fc",
        "self": {
            "uuid": "e1a44f06-4f74-4ec4-8774-daba104de749",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```