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
    * [.create(entity, item)](#Memory.create) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>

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

<a name="Memory.create"></a>

### Memory.create(entity, item) ⇒ [<code>Promise.&lt;Model&gt;</code>](#Model) \| [<code>Model</code>](#Model) \| <code>undefined</code>
Shortcut to create method of a table

**Kind**: static method of [<code>Memory</code>](#Memory)  

| Param | Type | Description |
| --- | --- | --- |
| entity | [<code>Model</code>](#Model) \| <code>String</code> | The key of the table |
| item | [<code>Model</code>](#Model) | Entity to save |

