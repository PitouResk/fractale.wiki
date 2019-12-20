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
    "uuid": "c5f44d5d-15fd-4e0b-a834-e3494b541d05",
    "self": {
        "uuid": "212cfeca-8f2f-454e-b38c-ed9b5ad8c05a",
        "self": {
            "uuid": "c5c26123-cd07-4a73-97a2-424e570e0ed8",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```