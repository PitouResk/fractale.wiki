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
    "uuid": "5d115aee-7c44-4365-a1e2-2a5c64757613",
    "value": "Hello",
    "children": [
        {
            "uuid": "053b48b1-5e2a-4bf7-b8ee-f6fd3d1b9703",
            "value": "world"
        },
        {
            "uuid": "1e6ecfbd-4de6-4047-9944-6478ccdc14e9",
            "value": "you"
        }
    ]
}
```