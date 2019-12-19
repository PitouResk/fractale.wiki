<a name="Table"></a>

## Table ⇐ [<code>InternalProvider</code>](#InternalProvider)
**Kind**: global class  
**Extends**: [<code>InternalProvider</code>](#InternalProvider)  
**Params**: [<code>Model</code>](#Model) model - The model that the table manage  
**Params**: [<code>Provider</code>](#Provider) provider - The provider used to save data in another place  

* [Table](#Table) ⇐ [<code>InternalProvider</code>](#InternalProvider)
    * [new Table()](#new_Table_new)
    * [.read(uuid)](#Table.read) ⇒ [<code>Model</code>](#Model) \| <code>undefined</code>
    * [.setProvider(Provider, options)](#Table.setProvider) ⇒ <code>Promise</code>

<a name="new_Table_new"></a>

### new Table()
Class which save data and relay to provider if exists

<a name="Table.read"></a>

### Table.read(uuid) ⇒ [<code>Model</code>](#Model) \| <code>undefined</code>
Get an entity saved by its ID

**Kind**: static method of [<code>Table</code>](#Table)  

| Param |
| --- |
| uuid | 

<a name="Table.setProvider"></a>

### Table.setProvider(Provider, options) ⇒ <code>Promise</code>
Set the provider to use and load datas saved inside

**Kind**: static method of [<code>Table</code>](#Table)  

| Param | Type | Description |
| --- | --- | --- |
| Provider | [<code>Provider</code>](#Provider) | The provider class to use |
| options | <code>Object</code> | Options passed to provider |

