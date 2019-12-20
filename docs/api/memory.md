## Memory
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| tables | Map | Map of tables with key, the model, and value, the table |
| provider | function ⎮ undefined | The provider class to use |


* [Memory](#markdown-header-memory)
    * [new Memory()](#markdown-header-new-memory)
    * [.createTable(model)](#markdown-header-memorycreatetablemodel-tableundefined) ⇒ Table ⎮ undefined
    * [.create(entity, item)](#markdown-header-memorycreateentity-item-promisemodelmodelundefined) ⇒ Promise.<Model> ⎮ Model ⎮ undefined

### new Memory()
Memory which manage save of an entity into stores

### Memory.createTable(model) ⇒ Table ⎮ undefined
Create a Table from a model

**Kind**: static method of [Memory](#markdown-header-new-memory)  

| Param |
| --- |
| model | 

### Memory.create(entity, item) ⇒ Promise.<Model> ⎮ Model ⎮ undefined
Shortcut to create method of a table

**Kind**: static method of [Memory](#markdown-header-new-memory)  

| Param | Type | Description |
| --- | --- | --- |
| entity | Model ⎮ String | The key of the table |
| item | Model | Entity to save |

