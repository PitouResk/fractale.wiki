<a name="Bridge"></a>

## Bridge
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Bridge name use in from/to shortcut method |


* [Bridge](#Bridge)
    * [new Bridge()](#new_Bridge_new)
    * [.import(props, options)](#Bridge.import) ⇒ [<code>Model</code>](#Model)
    * [.export(model, options)](#Bridge.export) ⇒ <code>Object</code>

<a name="new_Bridge_new"></a>

### new Bridge()
Base class that transform model into something else

<a name="Bridge.import"></a>

### Bridge.import(props, options) ⇒ [<code>Model</code>](#Model)
Import something into a Fractale Model

**Kind**: static method of [<code>Bridge</code>](#Bridge)  
**See**: Model  

| Param | Type | Description |
| --- | --- | --- |
| props | <code>Object</code> | Properties to transform |
| options | <code>Object</code> | Options passed with from shortcut method |

<a name="Bridge.export"></a>

### Bridge.export(model, options) ⇒ <code>Object</code>
Export a Fractale Model into something else

**Kind**: static method of [<code>Bridge</code>](#Bridge)  
**See**: Model  

| Param | Type | Description |
| --- | --- | --- |
| model | [<code>Model</code>](#Model) | Fractale Model to transform |
| options | <code>Object</code> | Options passed with from shortcut method |

