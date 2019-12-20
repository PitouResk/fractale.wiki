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
    "uuid": "7cc02288-f059-4941-9067-a80368ffc070",
    "self": {
        "uuid": "e8095f23-29fe-4ba3-afdb-6dac308a1d91",
        "self": {
            "uuid": "922130c4-9caf-46aa-b135-a3c629ce2909",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```