# EmojiReaction

Type: EmojiBase & any

Schema: [EmojiReaction](/api/models/emojireaction.md)

allOf:
  Reference: [EmojiBase](/api/models/emojibase.md); Type: EmojiBase

  Type: any
  
  - `emoji_code` (optional)
    Type: any
  
  - `emoji_name` (optional)
    Type: any
  
  - `reaction_type` (optional)
    Type: any
  
  - `user_id` (optional)
    Type: integer
    
    The ID of the user who added the reaction.
    
    **Changes**: New in Zulip 3.0 (feature level 2), which
    deprecated the `user` object.
    
  
  Additional properties: false