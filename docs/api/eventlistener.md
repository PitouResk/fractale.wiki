## EventListener
**Kind**: global class  
**Author**: Jocelyn Faihy <jocelyn@faihy.fr>  

* [EventListener](#markdown-header-eventlistener)
    * [new EventListener(ƒ_events)](#markdown-header-new-eventlistener_events)
    * [.emit(name, ...details)](#markdown-header-eventlisteneremitname-details)

### new EventListener(ƒ_events)
Enable event listener


| Param | Type | Description |
| --- | --- | --- |
| ƒ_events | Object | Map of events with key, the event name, and value, an array of listeners |

### EventListener.emit(name, ...details)
Proxy to dispatchEvent method

**Kind**: static method of [EventListener](#markdown-header-new-eventlistener_events)  
**See**: EventListener#dispatchEvent

| Param | Type | Description |
| --- | --- | --- |
| name | String | Event name |
| ...details | Object | Parameter send to callback |

