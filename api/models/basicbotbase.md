# BasicBotBase

Type: BasicBotBase

Schema: [BasicBotBase](/api/models/basicbotbase.md)

- `user_id` (optional)
  Type: integer
  
  The user ID of the bot.
  

- `default_sending_stream` (optional)
  Type: string; nullable
  
  The default sending channel of the bot. If `null`, the bot doesn't
  have a default sending channel.
  

- `default_events_register_stream` (optional)
  Type: string; nullable
  
  The default channel for which the bot receives events/register data.
  If `null`, the bot doesn't have such a default channel.
  

- `default_all_public_streams` (optional)
  Type: boolean
  
  Whether the bot can send messages to all channels by default.
  

- `services` (optional)
  Type: Array<object>
  
  An array containing extra configuration fields only relevant for
  outgoing webhook bots and embedded bots. This is always a single-element
  array.
  
  We consider this part of the Zulip API to be unstable; it is used only
  for UI elements for administering bots and is likely to change.
  
  
  Items:
    Type: object
    
    Object with extra configuration details for the bot. The fields in the
    object depend on the type of bot.
    
    
    oneOf:
      Type: object
      
      When the bot is an outgoing webhook.
      
      
      - `base_url` (optional)
        Type: string
        
        The URL the outgoing webhook is configured to post to.
        
      
      - `token` (optional)
        Type: string
        
        A unique token that the third-party service can use to confirm
        that the request is indeed coming from Zulip.
        
      
      - `interface` (optional)
        Type: integer
        
        An integer indicating what format requests are posted in:
        
        - 1 = Zulip's native outgoing webhook format.
        - 2 = Emulate the Slack outgoing webhook format.
        
      
      Additional properties: false
    
      Type: object
      
      When the bot is an embedded bot.
      
      
      - `service_name` (optional)
        Type: string
        
        The name of the bot.
        
      
      - `config_data` (optional)
        Reference: [BotConfiguration](/api/models/botconfiguration.md); Type: BotConfiguration
        
        A dictionary of string key/value pairs, which describe the configuration
        for the bot. These are usually details like API keys, and are unique to
        the integration/bot. Can be an empty dictionary.
        
      
      Additional properties: false