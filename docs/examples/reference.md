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
    "uuid": "526e58f7-5bbd-4c56-a934-dd5502bca44c",
    "self": {
        "uuid": "e3d44e43-80c6-4766-80c0-2060e38f98a9",
        "self": {
            "uuid": "dd8ba629-8e6c-40c7-afdc-f02e8eb46cec",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```