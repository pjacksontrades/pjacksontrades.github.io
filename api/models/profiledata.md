# ProfileData

Type: ProfileData

Only present if `is_bot` is false; bots can't have custom profile fields.

A dictionary containing custom profile field data for the user. Each entry
maps the integer ID of a custom profile field in the organization to a
dictionary containing the user's data for that field. Generally the data
includes just a single `value` key; for those custom profile fields
supporting Markdown, a `rendered_value` key will also be present.


Schema: [ProfileData](/api/models/profiledata.md)

Additional properties: 
  Type: object
  
  `{id}`: Object with data about what value the user filled in the custom
  profile field with that ID.
  
  
  - `value` (optional)
    Type: string
    
    User's personal value for this custom profile field.
    
  
  - `rendered_value` (optional)
    Type: string
    
    The `value` rendered in HTML. Will only be present for
    custom profile field types that support Markdown rendering.
    
    This user-generated HTML content should be rendered
    using the same CSS and client-side security protections
    as are used for message content.
    
    See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
    
  
  Additional properties: false