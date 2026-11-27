# Draft

Type: Draft

A dictionary for representing a message draft.


Schema: [Draft](/api/models/draft.md)

- `id` (optional)
  Type: integer
  
  The unique ID of the draft.
  
  
  readOnly: true

- `type` (required)
  Type: string
  
  The type of the draft. Either unaddressed (empty string), `"stream"`,
  or `"private"` (for one-on-one and group direct messages).
  
  
  enum: ["","stream","private"]

- `to` (required)
  Type: Array<integer>
  
  An array of the tentative target audience IDs. For channel
  messages, this should contain exactly 1 ID, the ID of the
  target channel. For direct messages, this should be an array
  of target user IDs. For unaddressed drafts, this is ignored,
  and clients should send an empty array.
  
  
  Items:
    Type: integer

- `topic` (required)
  Type: string
  
  For channel message drafts, the tentative topic name. For direct
  or unaddressed messages, this will be ignored and should ideally
  be the empty string. Should not contain null bytes.
  

- `content` (required)
  Type: string
  
  The body of the draft. Should not contain null bytes.
  

- `timestamp` (optional)
  Type: integer
  
  A Unix timestamp (seconds only) representing when the draft was
  last edited. When creating a draft, this key need not be present
  and it will be filled in automatically by the server.
  
  
  Example:
  
  ```json
  1595479019
  ```

Additional properties: false