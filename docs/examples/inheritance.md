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
    "uuid": "370dd256-7a84-4cfb-a300-ae8b4fed6562",
    "value": "Hello",
    "children": [
        {
            "uuid": "6b05f24e-6a52-4d9b-a0b7-c9f0150b4883",
            "value": "world"
        },
        {
            "uuid": "1127cea1-c7a1-4527-ada9-300fc9242fea",
            "value": "you"
        }
    ]
}
```