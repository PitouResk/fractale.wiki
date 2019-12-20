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
    "uuid": "72d027b3-5c4d-43d1-9ce4-da57a99deacb",
    "self": {
        "uuid": "429f91f4-af30-49c3-9316-097e49474b38",
        "self": {
            "uuid": "a49c8879-1a9b-4ff1-ad62-0b1ea1018685",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```