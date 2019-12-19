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
    "uuid": "c696608c-0036-42ac-9360-2a81ea97088c",
    "self": {
        "uuid": "36bd4650-f5ca-4ad5-a804-394c8d8633bd",
        "self": {
            "uuid": "6fa2aff6-72ad-4dac-b3aa-a02d7a3fe52e",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```