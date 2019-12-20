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
    "uuid": "571507a2-bffd-4b58-9cf7-7e70a68c84b4",
    "value": "Hello",
    "children": [
        {
            "uuid": "3281b116-9129-48e0-96f9-88b56339f1e5",
            "value": "world"
        },
        {
            "uuid": "42a5ba19-0dc6-406c-a7ce-99c0a6115473",
            "value": "you"
        }
    ]
}
```