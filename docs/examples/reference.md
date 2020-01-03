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
    "uuid": "b10960d9-665a-4766-9bdc-67aaf876f09b",
    "self": {
        "uuid": "f80598ea-fca4-4875-8486-ae8518959972",
        "self": {
            "uuid": "00b3d749-8589-4352-96d9-b0bfaf383311",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```