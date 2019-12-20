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
    "uuid": "9ee677d7-64a8-4a2f-97fe-b82417b3e78d",
    "value": "Hello",
    "children": [
        {
            "uuid": "18273bbf-16b7-49b6-9602-7c0441898bd1",
            "value": "world"
        },
        {
            "uuid": "c9090b59-d07c-48e9-9c58-02f11e22434c",
            "value": "you"
        }
    ]
}
```