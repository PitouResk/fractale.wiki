### Models

```javascript
const Inheritance_Child = Fractale.create("Inheritance_Child", {
    value: String
});

const Inheritance_Parent = Fractale.create("Inheritance_Parent", Inheritance_Child, {
    children: [
        Inheritance_Child
    ]
});
```

### Run

```javascript
const { Inheritance_Parent } = module.exports.get();
const instance = new Inheritance_Parent({
    value: 'Hello',
    children: [
        { value: 'world' },
        { value: 'you' },
    ]
});

_.test(instance.sayHelloTo(0), 'Hello world', `Expected "Hello world" got "${instance.sayHelloTo(0)}"`);
_.test(instance.sayHelloTo(1), 'Hello you', 'Error on parent method call');
_.test(instance.toUpperCase(), 'HELLO', 'Error on method inheritance');

resolve(instance);
```

### Results

```json
{
    "uuid": "2dcc8271-aa53-419b-b0a3-0945ce834882",
    "value": "Hello",
    "children": [
        {
            "uuid": "4e3feebc-123f-4f03-99ed-c76143a4b6dc",
            "value": "world"
        },
        {
            "uuid": "af4f0783-a903-47ba-8104-df5ea8fc2b72",
            "value": "you"
        }
    ]
}
```