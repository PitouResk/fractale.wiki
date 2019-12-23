### Models

```javascript
const Global_Options = Fractale.create("Global_Options", {
    transformed: Number
});
```

### Run

```javascript
const { Global_Options } = module.exports.get();

const instance = new Global_Options({
    transformed: 39,
});

_.test(instance.transformed, 39, 'Error on global option transform accessor with type percentage');

instance.transformed = '10%';

_.test(instance.transformed, 0.1, 'Error on global option transform accessor with type percentage');

resolve(instance);
```

### Results

```json
{
    "uuid": "ecd4bc2e-8839-4646-af4a-e1ac88b30ad9",
    "transformed": 0.1
}
```