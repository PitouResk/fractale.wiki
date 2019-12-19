<a name="EventListener"></a>

## EventListener
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  

* [EventListener](#EventListener)
    * [new EventListener(ƒ_events)](#new_EventListener_new)
    * [.emit(name, ...details)](#EventListener.emit)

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

