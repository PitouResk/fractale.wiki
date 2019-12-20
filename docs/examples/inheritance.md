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
    "uuid": "2a67f8cb-875d-483e-8e1e-76c2d9594973",
    "value": "Hello",
    "children": [
        {
            "uuid": "0ada7892-0173-4ba9-a5ad-20c22c4b1b1d",
            "value": "world"
        },
        {
            "uuid": "6d1e54f9-1910-4c79-b11e-2b8c87af525b",
            "value": "you"
        }
    ]
}
```