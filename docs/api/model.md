<a name="Model"></a>

## Model ⇐ [<code>EventListener</code>](#EventListener)
**Kind**: global class  
**Extends**: [<code>EventListener</code>](#EventListener)  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  

* [Model](#Model) ⇐ [<code>EventListener</code>](#EventListener)
    * [new Model(props)](#new_Model_new)
    * [.serialize(options)](#Model.serialize) ⇒ <code>Object</code>
    * [.deserialize(data)](#Model.deserialize)

<a name="new_Model_new"></a>

### new Model(props)
Default base model class


| Param | Type | Description |
| --- | --- | --- |
| props | <code>Object</code> | Properties pass to instance |

<a name="Model.serialize"></a>

### Model.serialize(options) ⇒ <code>Object</code>
Serialize entity into an object

**Kind**: static method of [<code>Model</code>](#Model)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> |  |
| options.depth | <code>Number</code> | Maximum depth to serialize |
| options.populate | <code>Boolean</code> \| <code>String</code> \| <code>function</code> | Specify if model child must be serialized or not |

<a name="Model.deserialize"></a>

### Model.deserialize(data)
Deserialize object into an entity properties

**Kind**: static method of [<code>Model</code>](#Model)  

| Param | Type |
| --- | --- |
| data | <code>Object</code> | 

