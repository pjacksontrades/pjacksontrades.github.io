# Reminder

Type: Reminder

Object containing details of the scheduled message.


Schema: [Reminder](/api/models/reminder.md)

- `reminder_id` (required)
  Type: integer
  
  The unique ID of the reminder, which can be used to
  delete the reminder.
  
  This is different from the unique ID that the message would have
  after being sent.
  

- `type` (required)
  Type: string
  
  The type of the reminder. Always set to `"private"`.
  
  
  enum: ["private"]

- `to` (required)
  Type: Array<integer>
  
  Contains the ID of the user who scheduled the reminder,
  and to which the reminder will be sent.
  
  
  Items:
    Type: integer

- `content` (required)
  Type: string
  
  The content/body of the reminder, in [Zulip-flavored Markdown](/help/format-your-message-using-markdown) format.
  
  See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
  

- `rendered_content` (required)
  Type: string
  
  The content/body of the reminder rendered in HTML.
  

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
  
  Whether the server has tried to send the reminder
  and it failed to successfully send.
  
  Clients that support unscheduling reminders
  should display scheduled messages with `"failed": true` with an
  indicator that the server failed to send the message at the
  scheduled time, so that the user is aware of the failure and can
  get the content of the scheduled message.
  

- `reminder_target_message_id` (required)
  Type: integer
  
  The ID of the message that the reminder is created for.
  

Additional properties: false