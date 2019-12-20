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
    "uuid": "19e878d0-2c9e-436b-8487-b1000273c537",
    "value": "Hello",
    "children": [
        {
            "uuid": "b8f59edb-5952-4fed-82a2-d7a29edf1cdc",
            "value": "world"
        },
        {
            "uuid": "09a2458a-d376-4996-a5f4-1287b3e1bafe",
            "value": "you"
        }
    ]
}
```