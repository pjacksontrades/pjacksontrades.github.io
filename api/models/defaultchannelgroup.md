# DefaultChannelGroup

Type: DefaultChannelGroup

Dictionary containing details of a default channel
group.


Schema: [DefaultChannelGroup](/api/models/defaultchannelgroup.md)

- `name` (optional)
  Type: string
  
  Name of the default channel group.
  

- `description` (optional)
  Type: string
  
  Description of the default channel group.
  

- `id` (optional)
  Type: integer
  
  The ID of the default channel group.
  

- `streams` (optional)
  Type: Array<integer>
  
  An array of IDs of all the channels in the default stream group.
  
  **Changes**: Before Zulip 10.0 (feature level 330), we sent array
  of dictionaries where each dictionary contained details about a
  single stream in the default stream group.
  
  
  Items:
    Type: integer

Additional properties: false