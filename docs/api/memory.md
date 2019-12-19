<a name="Memory"></a>

## Memory
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| tables | <code>Map</code> | Map of tables with key, the model, and value, the table |
| provider | <code>function</code> \| <code>undefined</code> | The provider class to use |


* [Memory](#Memory)
    * [new Memory()](#new_Memory_new)
    * [.createTable(model)](#Memory.createTable) ⇒ [<code>Table</code>](#Table) \| <code>undefined</code>
    * [.getTable(model)](#Memory.getTable) ⇒ [<code>Table</code>](#Table) \| <code>undefined</code>
    * [.setProvider(provider, options)](#Memory.setProvider) ⇒ [<code>Table</code>](#Table) \| <code>undefined</code>
    * [.create(entity, item)](#Memory.create) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>
    * [.read(entity, uuid)](#Memory.read) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>
    * [.update(entity, item)](#Memory.update) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>
    * [.delete(entity, uuid)](#Memory.delete) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>
    * [.clear(entity)](#Memory.clear) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>

<a name="new_Memory_new"></a>

### new Memory()
Memory which manage save of an entity into stores

<a name="Memory.createTable"></a>

### Memory.createTable(model) ⇒ [<code>Table</code>](#Table) \| <code>undefined</code>
Create a Table from a model

**Kind**: static method of [<code>Memory</code>](#Memory)  

| Param |
| --- |
| model | 

<a name="Memory.getTable"></a>

### Memory.getTable(model) ⇒ [<code>Table</code>](#Table) \| <code>undefined</code>
Get a table by model or model's name

**Kind**: static method of [<code>Memory</code>](#Memory)  

| Param | Type | Description |
| --- | --- | --- |
| model | [<code>Model</code>](#Model) \| <code>String</code> | the model or its name |

<a name="Memory.setProvider"></a>

### Memory.setProvider(provider, options) ⇒ [<code>Table</code>](#Table) \| <code>undefined</code>
Get a table by model or model's name

**Kind**: static method of [<code>Memory</code>](#Memory)  

| Param | Type | Description |
| --- | --- | --- |
| provider | <code>function</code> \| <code>String</code> | provider to use or its shortname |
| options | <code>Object</code> | options to passed to provider |

<a name="Memory.create"></a>

### Memory.create(entity, item) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>
Shortcut to create method of a table

**Kind**: static method of [<code>Memory</code>](#Memory)  

| Param | Type | Description |
| --- | --- | --- |
| entity | [<code>Model</code>](#Model) \| <code>String</code> | The key of the table |
| item | [<code>Model</code>](#Model) | Entity to save |

<a name="Memory.read"></a>

### Memory.read(entity, uuid) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>
Shortcut to read method of a table

**Kind**: static method of [<code>Memory</code>](#Memory)  

| Param | Type | Description |
| --- | --- | --- |
| entity | [<code>Model</code>](#Model) \| <code>String</code> | The key of the table |
| uuid | <code>String</code> | ID of the entity to read |

<a name="Memory.update"></a>

### Memory.update(entity, item) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>
Shortcut to update method of a table

**Kind**: static method of [<code>Memory</code>](#Memory)  

| Param | Type | Description |
| --- | --- | --- |
| entity | [<code>Model</code>](#Model) \| <code>String</code> | The key of the table |
| item | [<code>Model</code>](#Model) | Entity to save |

<a name="Memory.delete"></a>

### Memory.delete(entity, uuid) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>
Shortcut to delete method of a table

**Kind**: static method of [<code>Memory</code>](#Memory)  

| Param | Type | Description |
| --- | --- | --- |
| entity | [<code>Model</code>](#Model) \| <code>String</code> | The key of the table |
| uuid | <code>String</code> | ID of the entity to delete |

<a name="Memory.clear"></a>

### Memory.clear(entity) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>
Shortcut to clear method of a table

**Kind**: static method of [<code>Memory</code>](#Memory)  

| Param | Type | Description |
| --- | --- | --- |
| entity | [<code>Model</code>](#Model) \| <code>String</code> | The key of the table |

