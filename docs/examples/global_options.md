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
    "uuid": "da8e39eb-13ec-4e95-b745-a7bcf1c1c307",
    "transformed": 0.1
}
```