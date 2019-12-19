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
    "uuid": "d26971e5-caac-4d93-b5f8-14e3074b0e3b",
    "value": "Hello",
    "children": [
        {
            "uuid": "e6aefc80-07c4-4481-b217-217ad2a8e05d",
            "value": "world"
        },
        {
            "uuid": "1358c752-7ba3-4bda-beba-3b15ef1ff2b9",
            "value": "you"
        }
    ]
}
```