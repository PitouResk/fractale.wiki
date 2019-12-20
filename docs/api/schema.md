## Schema
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| classname | String | Model name |
| keys | Array.<String> | Schema keys |
| fields | Array.<PropertyType> | fields for this schema |
| values | Array.<PropertyType> | fields for this extended schema |
| default | Object | Properties default values |


* [Schema](#markdown-header-schema)
    * [new Schema(model, props)](#markdown-header-new-schemamodel-props)
    * [.evaluate(key, input, options)](#markdown-header-schemaevaluatekey-input-options-propertytype) ⇒ PropertyType

### new Schema(model, props)

| Param | Type | Description |
| --- | --- | --- |
| model | Model | Model attached to this schema |
| props | Object | Schema object |

### Schema.evaluate(key, input, options) ⇒ PropertyType
Evaluate what kind of property the input is

**Kind**: static method of [Schema](#markdown-header-new-schemamodel-props)  
**Throws**:

- SchemaError


| Param | Type |
| --- | --- |
| key | String | 
| input | * | 
| options | Object | 

