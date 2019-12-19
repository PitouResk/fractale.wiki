<a name="EventListener"></a>

## EventListener
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  

* [EventListener](#EventListener)
    * [new EventListener(ƒ_events)](#new_EventListener_new)
    * [.emit(name, ...details)](#EventListener.emit)
    * [.on(name, callback)](#EventListener.on)
    * [.off(name, callback)](#EventListener.off)
    * [.dispatchEvent(name, ...details)](#EventListener.dispatchEvent)
    * [.addEventListener(name, callback)](#EventListener.addEventListener)
    * [.removeEventListener(name, callback)](#EventListener.removeEventListener)

<a name="new_EventListener_new"></a>

### new EventListener(ƒ_events)
Enable event listener


| Param | Type | Description |
| --- | --- | --- |
| ƒ_events | <code>Object</code> | Map of events with key, the event name, and value, an array of listeners |

<a name="EventListener.emit"></a>

### EventListener.emit(name, ...details)
Proxy to dispatchEvent method

**Kind**: static method of [<code>EventListener</code>](#EventListener)  
**See**: EventListener#dispatchEvent  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Event name |
| ...details | <code>Object</code> | Parameter send to callback |

<a name="EventListener.on"></a>

### EventListener.on(name, callback)
Proxy to addEventListener method

**Kind**: static method of [<code>EventListener</code>](#EventListener)  
**Throws**:

- Error

**See**: EventListener#addEventListener  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Event name |
| callback | <code>function</code> | Callback called on event |

<a name="EventListener.off"></a>

### EventListener.off(name, callback)
Proxy to removeEventListener method

**Kind**: static method of [<code>EventListener</code>](#EventListener)  
**See**: EventListener#removeEventListener  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Event name |
| callback | <code>function</code> | Callback called on event |

<a name="EventListener.dispatchEvent"></a>

### EventListener.dispatchEvent(name, ...details)
Call listeners attached to an event

**Kind**: static method of [<code>EventListener</code>](#EventListener)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Event name |
| ...details | <code>Object</code> | Parameter send to callback |

<a name="EventListener.addEventListener"></a>

### EventListener.addEventListener(name, callback)
Add an event listener on an event

**Kind**: static method of [<code>EventListener</code>](#EventListener)  
**Throws**:

- Error


| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Event name |
| callback | <code>function</code> | Callback called on event |

<a name="EventListener.removeEventListener"></a>

### EventListener.removeEventListener(name, callback)
Remove an event listener on an event

**Kind**: static method of [<code>EventListener</code>](#EventListener)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Event name |
| callback | <code>function</code> | Callback called on event |

