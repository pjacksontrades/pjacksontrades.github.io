# BasicBot

Type: BasicBotBase & any

Schema: [BasicBot](/api/models/basicbot.md)

allOf:
  Reference: [BasicBotBase](/api/models/basicbotbase.md); Type: BasicBotBase

  Type: any
  
  - `user_id` (optional)
    Type: any
  
  - `default_sending_stream` (optional)
    Type: any; nullable
  
  - `default_events_register_stream` (optional)
    Type: any; nullable
  
  - `default_all_public_streams` (optional)
    Type: any
  
  - `services` (optional)
    Type: any
  
  Additional properties: false