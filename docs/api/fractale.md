## Fractale
Module endpoint

**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  

* [Fractale](#markdown-header-fractale)
    * [.Color](#markdown-header-fractalecolor)
    * [.SELF](#markdown-header-fractaleself)
    * [.factory](#markdown-header-fractalefactory)
    * [.helpers](#markdown-header-fractalehelpers)
    * [.library](#markdown-header-fractalelibrary)
    * [.memory](#markdown-header-fractalememory)
    * [.create()](#markdown-header-fractalecreate)
    * [.get()](#markdown-header-fractaleget)
    * [.setOption()](#markdown-header-fractalesetoption)
    * [.getOption()](#markdown-header-fractalegetoption)
    * [.setModel(_Model)](#markdown-header-fractalesetmodel_model)
    * [.getModel()](#markdown-header-fractalegetmodel-model) ⇒ Model
    * [.from(name)](#markdown-header-fractalefromname)
    * [.validate()](#markdown-header-fractalevalidate)
    * [.stringify(model, options)](#markdown-header-fractalestringifymodel-options)

### Fractale.Color
Fractale color shortcut

**Kind**: static property of [Fractale](#markdown-header-fractale)  

| Param | Type | Description |
| --- | --- | --- |
| Color | Class | The color class |

### Fractale.SELF
Keyword used for self-referenced model

**Kind**: static property of [Fractale](#markdown-header-fractale)  

| Param | Type | Description |
| --- | --- | --- |
| SELF | String | Value for self reference |

### Fractale.factory
Factory that create models

**Kind**: static property of [Fractale](#markdown-header-fractale)  
**See**: Factory

| Param | Type | Description |
| --- | --- | --- |
| factory | Factory | Fractale factory |

### Fractale.helpers
Fractale helpers

**Kind**: static property of [Fractale](#markdown-header-fractale)  
**See**: helpers

| Param | Type | Description |
| --- | --- | --- |
| helpers | Object | Object containing helpers |

### Fractale.library
Library that register models

**Kind**: static property of [Fractale](#markdown-header-fractale)  

| Param | Type | Description |
| --- | --- | --- |
| library | Library | Fractale library for models |

### Fractale.memory
Memory that register model instances

**Kind**: static property of [Fractale](#markdown-header-fractale)  

| Param | Type | Description |
| --- | --- | --- |
| memory | Memory | Fractale memory for entities |

### Fractale.create()
Proxy to Factory createModel method

**Kind**: static method of [Fractale](#markdown-header-fractale)  
**See**: Factory#createModel
### Fractale.get()
Proxy to Library get method

**Kind**: static method of [Fractale](#markdown-header-fractale)  
**See**: Library#get
### Fractale.setOption()
Proxy to Option set method

**Kind**: static method of [Fractale](#markdown-header-fractale)  
**See**: Option#set
### Fractale.getOption()
Proxy to Option get method

**Kind**: static method of [Fractale](#markdown-header-fractale)  
**See**: Option#get
### Fractale.setModel(_Model)
Set the Model base class

**Kind**: static method of [Fractale](#markdown-header-fractale)  

| Param | Type | Description |
| --- | --- | --- |
| _Model | Model | The model class to use |

### Fractale.getModel() ⇒ Model
Set the Model base class

**Kind**: static method of [Fractale](#markdown-header-fractale)  
**See**: Model
### Fractale.from(name)
Proxy to async model type

**Kind**: static method of [Fractale](#markdown-header-fractale)  

| Param | Type | Description |
| --- | --- | --- |
| name | Model ⎮ String | Model's name or Model itself |

### Fractale.validate()
Proxy to Factory validate method

**Kind**: static method of [Fractale](#markdown-header-fractale)  
**See**: Factory#validate
### Fractale.stringify(model, options)
Stringify a model

**Kind**: static method of [Fractale](#markdown-header-fractale)  

| Param | Type | Description |
| --- | --- | --- |
| model | Model | Model to stringify |
| options | Object |  |
| options.space | Number | Number of space to use for JSON.stringify |
| options.dependencies | Boolean | Define if model dependencies must be stringify with |

