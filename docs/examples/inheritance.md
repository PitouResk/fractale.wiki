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
    "uuid": "974342ab-e251-47f2-ae3b-ef26b1b487cf",
    "value": "Hello",
    "children": [
        {
            "uuid": "c6eaf9ed-32d9-4e53-ad42-b2bc4ebff7ab",
            "value": "world"
        },
        {
            "uuid": "a754691d-b759-4686-9684-c95df2ec14a4",
            "value": "you"
        }
    ]
}
```