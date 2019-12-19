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
    "uuid": "dbcbc5cb-6413-4245-a5ef-fb10a5991a50",
    "self": {
        "uuid": "c276dbac-9e94-4c85-8907-1a4170abd5dc",
        "self": {
            "uuid": "873af549-5de8-42db-9501-311cc0a085d7",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```