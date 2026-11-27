# SavedSnippet

Type: SavedSnippet

Object containing the details of the saved snippet.


Schema: [SavedSnippet](/api/models/savedsnippet.md)

- `id` (optional)
  Type: integer
  
  The unique ID of the saved snippet.
  

- `title` (optional)
  Type: string
  
  The title of the saved snippet.
  

- `content` (optional)
  Type: string
  
  The content of the saved snippet in [Zulip-flavored Markdown](/help/format-your-message-using-markdown) format.
  
  Clients should insert this content into a message when using
  a saved snippet.
  

- `date_created` (optional)
  Type: integer
  
  The UNIX timestamp for when the saved snippet was created, in
  UTC seconds.
  

Additional properties: false