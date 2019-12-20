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
    "uuid": "91bdeff1-483e-476b-90ac-bfbc314c0917",
    "value": "Hello",
    "children": [
        {
            "uuid": "fd92e033-eeb3-47ae-a72e-ec898f1ff8b2",
            "value": "world"
        },
        {
            "uuid": "28da2530-7c99-43b1-8201-062d397b36f1",
            "value": "you"
        }
    ]
}
```