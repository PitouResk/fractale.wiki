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
    "uuid": "9dccc486-fbc0-4fd5-a5ea-f3c8718defe8",
    "value": "Hello",
    "children": [
        {
            "uuid": "c54d00ad-bc5c-4ede-b6a9-36b94711d29c",
            "value": "world"
        },
        {
            "uuid": "9607a361-3e33-48de-b16f-7bb13f0824ca",
            "value": "you"
        }
    ]
}
```