# Bot

Type: BasicBotBase & any

Schema: [Bot](/api/models/bot.md)

allOf:
  Reference: [BasicBotBase](/api/models/basicbotbase.md); Type: BasicBotBase

  Type: any
  
  Object containing details of a bot.
  
  **Changes**: Removed `avatar_url`, `bot_type`, `email`,
  `full_name`, `is_active` and `owner_id` fields from the
  dictionary in Zulip 12.0 (feature level 474). Clients
  can get all these data from the corresponding user object.
  
  Removed `api_key` field from the dictionary in
  Zulip 12.0 (feature level 474). Clients now use
  [`GET /bots/{bot_id}/api_key`](/api/get-bot-api-key) to get
  api key for the bot.
  
  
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