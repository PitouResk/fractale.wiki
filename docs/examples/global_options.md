### Models

```javascript
const Global_Options = Fractale.create("Global_Options", {
    transformed: Fractale.with(Number, {})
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
    "uuid": "2ebc2ed8-f06d-44fd-8b2e-573ec8c12b1d",
    "transformed": 0.1
}
```