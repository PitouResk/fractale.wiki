## Plugins

Fractale add other custom types which need other optional modules

### Color

_Need `npm i -S teinte`_
```javascript
const Colored = Fractale.create('Colored', {
    color: Fractale.Color
});

const colored = new Colored({ color: '#0f0f0f' });
console.log(colored.hsl());
```

### Moment

> If moment module is installed Date will be automatically transform to moment instance

_Need `npm i -S moment`_
```javascript
const Article = Fractale.create('Article', {
    content: String,
    created_at: Date,
    updated_at: Date,
});

const article = new Article({
    content: 'This module is awesome',
    created_at: '2000-01-01',
    updated_at: '2000-01-01',
});
console.log(article.created_at.format('DD/MM/YYYY'));
```
