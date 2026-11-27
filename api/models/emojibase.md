# EmojiBase

Type: EmojiBase

Schema: [EmojiBase](/api/models/emojibase.md)

- `emoji_name` (optional)
  Type: string
  
  Name of the emoji.
  

- `emoji_code` (optional)
  Type: string
  
  A unique identifier, defining the specific emoji codepoint requested,
  within the namespace of the `reaction_type`.
  

- `reaction_type` (optional)
  Type: string
  
  A string indicating the type of emoji. Each emoji `reaction_type`
  has an independent namespace for values of `emoji_code`.
  
  Must be one of the following values:
  
  - `unicode_emoji` : In this namespace, `emoji_code` will be a
    dash-separated hex encoding of the sequence of Unicode codepoints
    that define this emoji in the Unicode specification.
  
  - `realm_emoji` : In this namespace, `emoji_code` will be the ID of
    the uploaded [custom emoji](/help/custom-emoji).
  
  - `zulip_extra_emoji` : These are special emoji included with Zulip.
    In this namespace, `emoji_code` will be the name of the emoji (e.g.
    "zulip").
  
  
  enum: ["unicode_emoji","realm_emoji","zulip_extra_emoji"]