<a name="Provider"></a>

## Provider
**Kind**: global class  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | Key formatted with the model slug and prefix_memory option |


* [Provider](#Provider)
    * [new Provider(model, options)](#new_Provider_new)
    * [.create()](#Provider.create)
    * [.update()](#Provider.update)
    * [.delete()](#Provider.delete)
    * [.clear()](#Provider.clear)

<a name="new_Provider_new"></a>

### new Provider(model, options)
Class that save entity in another place


| Param | Type | Description |
| --- | --- | --- |
| model | [<code>Model</code>](#Model) | Model that provider manage |
| options | <code>Object</code> | Provider options |

<a name="Provider.create"></a>

### Provider.create()
Save a new entity in another place

**Kind**: static method of [<code>Provider</code>](#Provider)  
**Params**: [<code>Model</code>](#Model) entity - Entity to save  
<a name="Provider.update"></a>

### Provider.update()
Save an existing entity in another place

**Kind**: static method of [<code>Provider</code>](#Provider)  
**Params**: [<code>Model</code>](#Model) entity - Entity to save  
<a name="Provider.delete"></a>

### Provider.delete()
Delete an existing entity in another place

**Kind**: static method of [<code>Provider</code>](#Provider)  
**Params**: <code>string</code> uuid - Entity ID  
<a name="Provider.clear"></a>

### Provider.clear()
Clear all values of the other place

**Kind**: static method of [<code>Provider</code>](#Provider)  
