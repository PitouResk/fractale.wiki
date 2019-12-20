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
    "uuid": "3341808c-4456-4649-9041-2376e4f93436",
    "self": {
        "uuid": "0519e82b-a860-42e3-b202-5b9f741014eb",
        "self": {
            "uuid": "c80aa83c-815c-4cbb-b9c1-e9c55412e1f3",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```