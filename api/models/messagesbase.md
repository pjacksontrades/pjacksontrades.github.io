# MessagesBase

Type: MessagesBase

Object containing details of the message.


Schema: [MessagesBase](/api/models/messagesbase.md)

- `avatar_url` (optional)
  Type: string; nullable
  
  The URL of the message sender's avatar. Can be `null` only if
  the current user has access to the sender's real email address
  and `client_gravatar` was `true`.
  
  If `null`, then the sender has not uploaded an avatar in Zulip,
  and the client can compute the gravatar URL by hashing the
  sender's email address, which corresponds in this case to their
  real email address.
  
  **Changes**: Before Zulip 7.0 (feature level 163), access to a
  user's real email address was a realm-level setting. As of this
  feature level, `email_address_visibility` is a user setting.
  

- `client` (optional)
  Type: string
  
  A Zulip "client" string, describing what Zulip client
  sent the message.
  

- `content` (optional)
  Type: string
  
  The content/body of the message.
  When `apply_markdown` is set, it will be in HTML format.
  
  See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
  

- `content_type` (optional)
  Type: string
  
  The HTTP `content_type` for the message content. This
  will be `text/html` or `text/x-markdown`, depending on
  whether `apply_markdown` was set.
  
  See the help center article on [message formatting](/help/format-your-message-using-markdown) for details on Zulip-flavored Markdown.
  

- `display_recipient` (optional)
  Type: string | Array<object>
  
  Data on the recipient of the message. Will be one of the following:
  
  
  oneOf:
    Type: string
    
    The name of the channel the message was received in.
    
  
    Type: Array<object>
    
    An array of dictionaries containing basic data on the users who
    received the message.
    
    
    Items:
      Type: object
      
      - `id` (optional)
        Type: integer
        
        ID of the user.
        
      
      - `email` (optional)
        Type: string
        
        Zulip API email of the user.
        
      
      - `full_name` (optional)
        Type: string
        
        Full name of the user.
        
      
      - `is_mirror_dummy` (optional)
        Type: boolean
        
        Whether the user is a mirror dummy.
        
      
      Additional properties: false

- `edit_history` (optional)
  Type: Array<object>
  
  An array of objects, with each object documenting the
  changes in a previous edit made to the message,
  ordered chronologically from most recent to least recent
  edit.
  
  Not present if the message has never been edited or moved,
  or if [viewing message edit history][edit-history-access]
  is not allowed in the organization.
  
  Every object will contain `user_id` and `timestamp`.
  
  The other fields are optional, and will be present or not
  depending on whether the channel, topic, and/or message
  content were modified in the edit event. For example, if
  only the topic was edited, only `prev_topic` and `topic`
  will be present in addition to `user_id` and `timestamp`.
  
  [edit-history-access]: /help/restrict-message-edit-history-access
  
  **Changes**: In Zulip 10.0 (feature level 284), removed the
  `prev_rendered_content_version` field as it is an internal
  server implementation detail not used by any client.
  
  
  Items:
    Type: object
    
    - `prev_content` (optional)
      Type: string
      
      Only present if message's content was edited.
      
      The content of the message immediately prior to this
      edit event.
      
    
    - `prev_rendered_content` (optional)
      Type: string
      
      Only present if message's content was edited.
      
      The rendered HTML representation of `prev_content`.
      
      See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
      
    
    - `prev_stream` (optional)
      Type: integer
      
      Only present if message's channel was edited.
      
      The channel ID of the message immediately prior to this
      edit event.
      
      **Changes**: New in Zulip 3.0 (feature level 1).
      
    
    - `prev_topic` (optional)
      Type: string
      
      Only present if message's topic was edited.
      
      The topic of the message immediately prior to this
      edit event.
      
      **Changes**: New in Zulip 5.0 (feature level 118).
      Previously, this field was called `prev_subject`;
      clients are recommended to rename `prev_subject` to
      `prev_topic` if present for compatibility with
      older Zulip servers.
      
    
    - `stream` (optional)
      Type: integer
      
      Only present if message's channel was edited.
      
      The ID of the channel containing the message
      immediately after this edit event.
      
      **Changes**: New in Zulip 5.0 (feature level 118).
      
    
    - `timestamp` (required)
      Type: integer
      
      The UNIX timestamp for the edit.
      
    
    - `topic` (optional)
      Type: string
      
      Only present if message's topic was edited.
      
      The topic of the message immediately after this edit event.
      
      **Changes**: New in Zulip 5.0 (feature level 118).
      
    
    - `user_id` (required)
      Type: integer; nullable
      
      The ID of the user that made the edit.
      
      Will be `null` only for edit history
      events predating March 2017.
      
      Clients can display edit history events where this
      is `null` as modified by either the sender (for content
      edits) or an unknown user (for topic edits).
      
    
    Additional properties: false

- `id` (optional)
  Type: integer
  
  The unique message ID. Messages should always be
  displayed sorted by ID.
  

- `is_me_message` (optional)
  Type: boolean
  
  Whether the message is a [/me status message][status-messages]
  
  [status-messages]: /help/format-your-message-using-markdown#status-messages
  

- `last_edit_timestamp` (optional)
  Type: integer
  
  The UNIX timestamp for when the message's content was last edited, in
  UTC seconds.
  
  Not present if the message's content has never been edited.
  
  Clients should use this field, rather than parsing the `edit_history`
  array, to display an indicator that the message has been edited.
  
  **Changes**: Prior to Zulip 10.0 (feature level 365), this was the
  time when the message was last edited or moved.
  

- `last_moved_timestamp` (optional)
  Type: integer
  
  The UNIX timestamp for when the message was last moved to a different
  channel or topic, in UTC seconds.
  
  Not present if the message has never been moved, or if the only topic
  moves for the message are [resolving or unresolving](/help/resolve-a-topic)
  the message's topic.
  
  Clients should use this field, rather than parsing the `edit_history`
  array, to display an indicator that the message has been moved.
  
  **Changes**: New in Zulip 10.0 (feature level 365). Previously,
  parsing the `edit_history` array was required in order to correctly
  display moved message indicators.
  

- `reactions` (optional)
  Type: Array<EmojiReaction>
  
  Data on any [reactions](/help/emoji-reactions) to the message,
  ordered chronologically from oldest to newest reaction.
  
  **Changes**: In Zulip 10.0 (feature level 328), the deprecated `user`
  object was removed from the data for each reaction. It contained the
  following information about the user who added the reaction: `id`,
  `email`, `full_name` and `is_mirror_dummy`.
  
  
  Items:
    Reference: [EmojiReaction](/api/models/emojireaction.md); Type: EmojiBase & any

- `recipient_id` (optional)
  Type: integer
  
  A unique ID for the set of users receiving the
  message (either a channel or group of users). Useful primarily
  for hashing.
  
  **Changes**: In Zulip 12.0 (feature level 482),
  `recipient_id` in 1:1 direct messages changed to a new
  value; it still has the semantics of "the 1:1 conversation
  with a specific user," but the raw value changed due to
  internal changes.
  
  Before Zulip 10.0 (feature level 327), `recipient_id`
  was the same across all incoming 1:1 direct messages. Now, each
  incoming message uniquely shares a `recipient_id` with outgoing
  messages in the same conversation.
  

- `sender_email` (optional)
  Type: string
  
  The Zulip API email address of the message's sender.
  

- `sender_full_name` (optional)
  Type: string
  
  The full name of the message's sender.
  

- `sender_id` (optional)
  Type: integer
  
  The user ID of the message's sender.
  

- `sender_realm_str` (optional)
  Type: string
  
  A string identifier for the realm the sender is in. Unique only within
  the context of a given Zulip server.
  
  E.g. on `example.zulip.com`, this will be `example`.
  

- `stream_id` (optional)
  Type: integer
  
  Only present for channel messages; the ID of the channel.
  

- `subject` (optional)
  Type: string
  
  The `topic` of the message. Currently always `""` for direct messages,
  though this could change if Zulip adds support for topics in direct
  message conversations.
  
  The field name is a legacy holdover from when topics were
  called "subjects" and will eventually change.
  
  For clients that don't support the `empty_topic_name` [client capability][client-capabilities],
  the empty string value is replaced with the value of `realm_empty_topic_display_name`
  found in the [POST /register](/api/register-queue) response, for channel messages.
  
  **Changes**: Before Zulip 10.0 (feature level 334), `empty_topic_name`
  client capability didn't exist and empty string as the topic name for
  channel messages wasn't allowed.
  
  [client-capabilities]: /api/register-queue#parameter-client_capabilities
  

- `submessages` (optional)
  Type: Array<object>
  
  Data used for certain experimental Zulip integrations.
  
  
  Items:
    Type: object
    
    - `msg_type` (optional)
      Type: string
      
      The type of the message.
      
    
    - `content` (optional)
      Type: string
      
      The new content of the submessage.
      
    
    - `message_id` (optional)
      Type: integer
      
      The ID of the message to which the submessage has been added.
      
    
    - `sender_id` (optional)
      Type: integer
      
      The ID of the user who sent the message.
      
    
    - `id` (optional)
      Type: integer
      
      The ID of the submessage.
      
    
    Additional properties: false

- `timestamp` (optional)
  Type: integer
  
  The UNIX timestamp for when the message was sent,
  in UTC seconds.
  

- `topic_links` (optional)
  Type: Array<object>
  
  Data on any links to be included in the `topic`
  line (these are generated by [custom linkification
  filters](/help/add-a-custom-linkifier) that match content in the
  message's topic.)
  
  **Changes**: This field contained a list of urls before
  Zulip 4.0 (feature level 46).
  
  New in Zulip 3.0 (feature level 1). Previously, this field was called
  `subject_links`; clients are recommended to rename `subject_links` to `topic_links`
  if present for compatibility with older Zulip servers.
  
  
  Items:
    Type: object
    
    - `text` (optional)
      Type: string
      
      The original link text present in the topic.
      
    
    - `url` (optional)
      Type: string
      
      The expanded target url which the link points to.
      
    
    Additional properties: false

- `type` (optional)
  Type: string
  
  The type of the message: `"stream"` or `"private"`.
  