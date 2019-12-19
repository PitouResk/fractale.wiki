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
    "uuid": "24077f39-36af-4696-8b3c-8779053f0ddc",
    "value": "Hello",
    "children": [
        {
            "uuid": "809edcdb-e376-4b08-8e9f-dd7c983d8e8a",
            "value": "world"
        },
        {
            "uuid": "57bd09c9-9992-4875-9e34-3e1674483f76",
            "value": "you"
        }
    ]
}
```