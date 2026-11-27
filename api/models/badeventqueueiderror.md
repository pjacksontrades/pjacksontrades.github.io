# BadEventQueueIdError

Type: JsonResponseBase & any & any

Schema: [BadEventQueueIdError](/api/models/badeventqueueiderror.md)

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  Example:
  
  ```json
  {
    "code": "BAD_EVENT_QUEUE_ID",
    "msg": "Bad event queue ID: fb67bf8a-c031-47cc-84cf-ed80accacda8",
    "queue_id": "fb67bf8a-c031-47cc-84cf-ed80accacda8",
    "result": "error"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `code` (optional)
    Type: any
  
  - `queue_id` (optional)
    Type: string
    
    The string that identifies the invalid event queue.
    
  
  Additional properties: false