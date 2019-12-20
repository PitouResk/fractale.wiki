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
    "uuid": "78a81094-6aac-4a50-a792-ba6dd439c250",
    "value": "Hello",
    "children": [
        {
            "uuid": "67e87da3-7d6e-4e49-a1f5-f2dbd70f4a93",
            "value": "world"
        },
        {
            "uuid": "a144fa82-958c-4be0-a88d-06451aaca7cb",
            "value": "you"
        }
    ]
}
```