# Attachment

Type: Attachment

Dictionary containing details of a file uploaded by a user.


Schema: [Attachment](/api/models/attachment.md)

- `id` (optional)
  Type: integer
  
  The unique ID for the attachment.
  

- `name` (optional)
  Type: string
  
  Name of the uploaded file.
  

- `path_id` (optional)
  Type: string
  
  A representation of the path of the file within the
  repository of user-uploaded files. If the `path_id` of a
  file is `{realm_id}/ab/cdef/temp_file.py`, its URL will be:
  `{server_url}/user_uploads/{realm_id}/ab/cdef/temp_file.py`.
  

- `size` (optional)
  Type: integer
  
  Size of the file in bytes.
  

- `create_time` (optional)
  Type: integer
  
  Time when the attachment was uploaded as a UNIX timestamp.
  
  **Changes**: Before Zulip 12.0 (feature level 443), this value
  was milliseconds since the epoch, not seconds.
  
  Changed in Zulip 3.0 (feature level 22). This field was
  previously a floating point number.
  

- `message_ids` (optional)
  Type: Array<integer>
  
  Array containing the IDs of messages that reference this
  [uploaded file](/api/upload-file). This includes messages
  sent by any user in the Zulip organization who sent a
  message containing a link to the uploaded file.
  
  **Changes**: In Zulip 12.0 (feature level 472), this
  replaced the previous `messages` field, which was an array
  of objects containing both `id` and `date_sent` properties.
  
  
  Items:
    Type: integer

Additional properties: false