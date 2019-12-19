<a name="Table"></a>

## Table ⇐ [<code>InternalProvider</code>](#InternalProvider)
**Kind**: global class  
**Extends**: [<code>InternalProvider</code>](#InternalProvider)  

* [Table](#Table) ⇐ [<code>InternalProvider</code>](#InternalProvider)
    * [new Table(model, provider)](#new_Table_new)
    * [.read(uuid)](#Table.read) ⇒ [<code>Model</code>](#Model) \| <code>undefined</code>

<a name="new_Table_new"></a>

### new Table(model, provider)
Class which save data and relay to provider if exists


| Param | Type | Description |
| --- | --- | --- |
| model | [<code>Model</code>](#Model) | The model that the table manage |
| provider | [<code>Provider</code>](#Provider) | The provider used to save data in another place |

<a name="Table.read"></a>

### Table.read(uuid) ⇒ [<code>Model</code>](#Model) \| <code>undefined</code>
Get an entity saved by its ID

**Kind**: static method of [<code>Table</code>](#Table)  

| Param |
| --- |
| uuid | 

