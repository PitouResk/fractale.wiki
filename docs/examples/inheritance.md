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
    "uuid": "8b87c8b1-a470-400d-90fc-b881a5f04d20",
    "value": "Hello",
    "children": [
        {
            "uuid": "3124944e-b22c-421e-bc1a-3849bbbb8b4b",
            "value": "world"
        },
        {
            "uuid": "3c93af57-90dc-4541-a7d6-7c5e2881c634",
            "value": "you"
        }
    ]
}
```