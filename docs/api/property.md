<a name="Property"></a>

## Property
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  

* [Property](#Property)
    * [new Property(instance, type)](#new_Property_new)
    * [.explode(key)](#Property.explode) ⇒ [<code>Property</code>](#Property)
    * [.split(idx)](#Property.split) ⇒ [<code>Property</code>](#Property)
    * [.set(value, name)](#Property.set) ⇒ [<code>Property</code>](#Property)
    * [.get(name)](#Property.get) ⇒ <code>\*</code>
    * [.serialize(options)](#Property.serialize) ⇒ <code>\*</code>
    * [.validate(value)](#Property.validate)

<a name="new_Property_new"></a>

### new Property(instance, type)

| Param | Type |
| --- | --- |
| instance | [<code>Model</code>](#Model) | 
| type | [<code>PropertyType</code>](#PropertyType) | 

<a name="Property.explode"></a>

### Property.explode(key) ⇒ [<code>Property</code>](#Property)
Create a new property for ModelPropertyType
It helps for display comprehensible errors

**Kind**: static method of [<code>Property</code>](#Property)  

| Param | Type |
| --- | --- |
| key | <code>String</code> | 

<a name="Property.split"></a>

### Property.split(idx) ⇒ [<code>Property</code>](#Property)
Create a new property for ArrayPropertyType
It helps for display comprehensible errors

**Kind**: static method of [<code>Property</code>](#Property)  

| Param | Type |
| --- | --- |
| idx | <code>Number</code> | 

<a name="Property.set"></a>

### Property.set(value, name) ⇒ [<code>Property</code>](#Property)
Set the value after its formatting

**Kind**: static method of [<code>Property</code>](#Property)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>\*</code> |  |
| name | <code>String</code> | Field name |

<a name="Property.get"></a>

### Property.get(name) ⇒ <code>\*</code>
Get the value after its formatting

**Kind**: static method of [<code>Property</code>](#Property)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Field name |

<a name="Property.serialize"></a>

### Property.serialize(options) ⇒ <code>\*</code>
Serialize the current value

**Kind**: static method of [<code>Property</code>](#Property)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>String</code> | Options for serialization |

<a name="Property.validate"></a>

### Property.validate(value)
Validate a value for this property type

**Kind**: static method of [<code>Property</code>](#Property)  
**Throws**:

- IncorrectTypeError
- ValidatorError


| Param |
| --- |
| value | 

