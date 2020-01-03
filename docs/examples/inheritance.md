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
    "uuid": "09eaadf7-7f9d-4d24-9054-da596100465e",
    "value": "Hello",
    "children": [
        {
            "uuid": "e51496e4-00e0-48e9-9681-f8d24269b3b2",
            "value": "world"
        },
        {
            "uuid": "7d7bd24f-7f4e-4887-aaf1-a05a4c9e900b",
            "value": "you"
        }
    ]
}
```