<a name="Schema"></a>

## Schema
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| classname | <code>String</code> | Model name |
| keys | <code>Array.&lt;String&gt;</code> | Schema keys |
| fields | [<code>Array.&lt;PropertyType&gt;</code>](#PropertyType) | fields for this schema |
| values | [<code>Array.&lt;PropertyType&gt;</code>](#PropertyType) | fields for this extended schema |
| default | <code>Object</code> | Properties default values |


* [Schema](#Schema)
    * [new Schema(model, props)](#new_Schema_new)
    * [.evaluate(key, input, options)](#Schema.evaluate) ⇒ [<code>PropertyType</code>](#PropertyType)

<a name="new_Schema_new"></a>

### new Schema(model, props)

| Param | Type | Description |
| --- | --- | --- |
| model | [<code>Model</code>](#Model) | Model attached to this schema |
| props | <code>Object</code> | Schema object |

<a name="Schema.evaluate"></a>

### Schema.evaluate(key, input, options) ⇒ [<code>PropertyType</code>](#PropertyType)
Evaluate what kind of property the input is

**Kind**: static method of [<code>Schema</code>](#Schema)  
**Throws**:

- SchemaError


| Param | Type |
| --- | --- |
| key | <code>String</code> | 
| input | <code>\*</code> | 
| options | <code>Object</code> | 

