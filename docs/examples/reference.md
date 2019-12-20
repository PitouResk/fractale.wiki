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
    "uuid": "35ba5695-d37e-4017-b12b-9270cf643b25",
    "self": {
        "uuid": "b3b97e8a-a3cb-47d1-88be-6cbdee5e881e",
        "self": {
            "uuid": "f63e3231-9047-4bbc-b28d-36c9175cf01a",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```