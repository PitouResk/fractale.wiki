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
    "uuid": "7a2a723a-f404-4c56-b80d-a787e1980a23",
    "value": "Hello",
    "children": [
        {
            "uuid": "bc1c9250-965e-4c9c-90b4-ddd64077e1bd",
            "value": "world"
        },
        {
            "uuid": "dbc3cfc2-5c09-434e-a8b8-4a2e4c52a834",
            "value": "you"
        }
    ]
}
```