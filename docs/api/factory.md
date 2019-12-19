<a name="Factory"></a>

## Factory
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  

* [Factory](#Factory)
    * [.validate(name)](#Factory.validate)
    * [.createModel(name, parent, schema, options)](#Factory.createModel) ⇒ [<code>Model</code>](#Model)

<a name="Factory.validate"></a>

### Factory.validate(name)
Check if model name is already used

**Kind**: static method of [<code>Factory</code>](#Factory)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Name of the model |

<a name="Factory.createModel"></a>

### Factory.createModel(name, parent, schema, options) ⇒ [<code>Model</code>](#Model)
Create a model class

**Kind**: static method of [<code>Factory</code>](#Factory)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Name of the model |
| parent | <code>String</code> \| [<code>Model</code>](#Model) | Parent from which the schema is inherited |
| schema | <code>Object</code> | Schema of the model |
| options | <code>Object</code> |  |

