# ScheduledMessageBase

Type: ScheduledMessageBase

Object containing details of the scheduled message.


Schema: [ScheduledMessageBase](/api/models/scheduledmessagebase.md)

- `scheduled_message_id` (required)
  Type: integer
  
  The unique ID of the scheduled message, which can be used to
  modify or delete the scheduled message.
  
  This is different from the unique ID that the message will have
  after it is sent.
  

- `type` (required)
  Type: string
  
  The type of the scheduled message. Either `"stream"` or `"private"`.
  
  
  enum: ["stream","private"]

- `to` (required)
  Type: integer | Array<integer>
  
  The scheduled message's tentative target audience.
  
  For channel messages, it will be the unique ID of the target
  channel. For direct messages, it will be an array with the
  target users' IDs.
  
  
  oneOf:
    Type: integer
  
    Type: Array<integer>
    
    Items:
      Type: integer

- `topic` (optional)
  Type: string
  
  Only present if `type` is `"stream"`.
  
  The topic for the channel message.
  

- `content` (required)
  Type: string
  
  The content/body of the scheduled message, in [Zulip-flavored Markdown](/help/format-your-message-using-markdown) format.
  
  See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
  

- `rendered_content` (required)
  Type: string
  
  The content/body of the scheduled message rendered in HTML.
  

- `scheduled_delivery_timestamp` (required)
  Type: integer
  
  The UNIX timestamp for when the message will be sent
  by the server, in UTC seconds.
  
  
  Example:
  
  ```json
  1595479019
  ```

- `failed` (required)
  Type: boolean
  
  Whether the server has tried to send the scheduled message
  and it failed to successfully send.
  
  Clients that support unscheduling and editing scheduled messages
  should display scheduled messages with `"failed": true` with an
  indicator that the server failed to send the message at the
  scheduled time, so that the user is aware of the failure and can
  get the content of the scheduled message.
  
  **Changes**: New in Zulip 7.0 (feature level 181).
  

Additional properties: false