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
    "uuid": "4380fa37-4306-46fc-9f57-1f3c4e7e40e1",
    "value": "Hello",
    "children": [
        {
            "uuid": "0bc6b018-4f3b-4449-846b-c42fa751a9bc",
            "value": "world"
        },
        {
            "uuid": "2abfeea1-a3eb-401e-ad2e-00f04d6164c3",
            "value": "you"
        }
    ]
}
```