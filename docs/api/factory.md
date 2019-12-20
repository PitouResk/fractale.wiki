## Factory
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  

* [Factory](#markdown-header-factory)
    * [.validate(name)](#markdown-header-factoryvalidatename)
    * [.createModel(name, parent, schema, options)](#markdown-header-factorycreatemodelname-parent-schema-options-model) ⇒ Model

### Factory.validate(name)
Check if model name is already used

**Kind**: static method of [Factory](#markdown-header-factory)  

| Param | Type | Description |
| --- | --- | --- |
| name | String | Name of the model |

### Factory.createModel(name, parent, schema, options) ⇒ Model
Create a model class

**Kind**: static method of [Factory](#markdown-header-factory)  

| Param | Type | Description |
| --- | --- | --- |
| name | String | Name of the model |
| parent | String ⎮ Model | Parent from which the schema is inherited |
| schema | Object | Schema of the model |
| options | Object |  |

