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
    "uuid": "e27585ba-8726-4acc-b6db-5264dea046f9",
    "self": {
        "uuid": "2a9e631b-1179-4731-8801-675050cc400e",
        "self": {
            "uuid": "6f55f141-127c-4a1c-bc32-b3c471873ec3",
            "value": "foo"
        },
        "value": "bar"
    },
    "value": "hello"
}
```