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
    "uuid": "010dd2e4-f182-4e0e-8c32-93d7632d6fd9",
    "value": "Hello",
    "children": [
        {
            "uuid": "6f4c0957-1020-4d3a-b68d-bce55957c0f8",
            "value": "world"
        },
        {
            "uuid": "b61c9b20-12dc-479d-aa0d-56cc9f2b3362",
            "value": "you"
        }
    ]
}
```