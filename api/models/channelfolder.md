# ChannelFolder

Type: ChannelFolder

Object containing the channel folder's attributes.


Schema: [ChannelFolder](/api/models/channelfolder.md)

- `id` (optional)
  Type: integer
  
  The unique ID of the channel folder.
  

- `name` (optional)
  Type: string
  
  The name of the channel folder.
  

- `order` (optional)
  Type: integer
  
  This value determines in which order the channel folder should be
  displayed in the UI. The value is 0 indexed, and a channel folder with
  a lower value should be displayed before channel folders with higher
  values.
  
  **Changes**: New in Zulip 11.0 (feature level 414).
  

- `date_created` (optional)
  Type: integer; nullable
  
  The UNIX timestamp for when the channel folder was created,
  in UTC seconds.
  

- `creator_id` (optional)
  Type: integer; nullable
  
  The ID of the user who created the channel folder.
  

- `description` (optional)
  Type: string
  
  The description of the channel folder. Can be an empty string.
  
  See [Markdown message formatting](/api/message-formatting) for details
  on Zulip's HTML format.
  

- `rendered_description` (optional)
  Type: string
  
  The description of the channel folder rendered as HTML, intended to be
  used for UI that displays the channel folder description.
  
  Clients should use the standard Zulip rendered_markdown CSS when
  displaying this content so that emoji, LaTeX, and other syntax work
  correctly. And any client-side security logic for user-generated
  message content should be applied when displaying this HTML as though
  it were the body of a Zulip message.
  

- `is_archived` (optional)
  Type: boolean
  
  Whether the channel folder is archived or not.
  

Additional properties: false