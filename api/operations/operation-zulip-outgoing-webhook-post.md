# Outgoing webhooks

`POST /zulip-outgoing-webhook`

Outgoing webhooks allow you to build or set up Zulip integrations which are
notified when certain types of messages are sent in Zulip.


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Responses:

- 200: Success


Content type: application/json

Type: object

This is an example of the JSON payload that the Zulip server will `POST`
to your server:


Example:

```json
{
  "data": "@**Outgoing webhook test** Zulip is the world’s most productive group chat!",
  "trigger": "mention",
  "token": "xvOzfurIutdRRVLzpXrIIHXJvNfaJLJ0",
  "message": {
    "subject": "Verona2",
    "sender_email": "iago@zulip.com",
    "timestamp": 1527876931,
    "client": "website",
    "submessages": [],
    "recipient_id": 20,
    "topic_links": [],
    "sender_full_name": "Iago",
    "avatar_url": "https://secure.gravatar.com/avatar/1f4f1575bf002ae562fea8fc4b861b09?d=identicon&version=1",
    "rendered_content": "<p><span class=\"user-mention\" data-user-id=\"25\">@Outgoing webhook test</span> Zulip is the world’s most productive group chat!</p>",
    "sender_id": 5,
    "stream_id": 5,
    "content": "@**Outgoing webhook test** Zulip is the world’s most productive group chat!",
    "display_recipient": "Verona",
    "type": "stream",
    "id": 112,
    "is_me_message": false,
    "reactions": [],
    "sender_realm_str": "zulip"
  },
  "bot_email": "outgoing-bot@localhost",
  "bot_full_name": "Outgoing webhook test"
}
```

- `bot_email` (optional)
  Type: string
  
  Email of the bot user.
  

- `bot_full_name` (optional)
  Type: string
  
  The full name of the bot user.
  

- `data` (optional)
  Type: string
  
  The message content, in raw [Zulip-flavored Markdown](/help/format-your-message-using-markdown) format (not rendered to HTML).
  

- `trigger` (optional)
  Type: string
  
  What aspect of the message triggered the outgoing webhook notification.
  Possible values include `direct_message` and `mention`.
  
  **Changes**: In Zulip 8.0 (feature level 201), renamed the trigger
  `private_message` to `direct_message`.
  

- `token` (optional)
  Type: string
  
  A string of alphanumeric characters that can be used to authenticate the
  webhook request (each bot user uses a fixed token). You can get the token used by a given outgoing webhook bot
  in the `zuliprc` file downloaded when creating the bot.
  

- `message` (optional)
  Type: MessagesBase & any
  
  A dictionary containing details on the message that triggered the
  outgoing webhook, in the format used by [`GET /messages`](/api/get-messages).
  
  
  allOf:
    Reference: [MessagesBase](/api/models/messagesbase.md); Type: MessagesBase
    
    Object containing details of the message.
    
  
    Type: any
    
    - `avatar_url` (optional)
      Type: any; nullable
    
    - `client` (optional)
      Type: any
    
    - `content` (optional)
      Type: any
    
    - `content_type` (optional)
      Type: any
    
    - `display_recipient` (optional)
      Type: any
    
    - `edit_history` (optional)
      Type: any
    
    - `id` (optional)
      Type: any
    
    - `is_me_message` (optional)
      Type: any
    
    - `last_edit_timestamp` (optional)
      Type: any
    
    - `last_moved_timestamp` (optional)
      Type: any
    
    - `reactions` (optional)
      Type: any
    
    - `recipient_id` (optional)
      Type: any
    
    - `sender_email` (optional)
      Type: any
    
    - `sender_full_name` (optional)
      Type: any
    
    - `sender_id` (optional)
      Type: any
    
    - `sender_realm_str` (optional)
      Type: any
    
    - `stream_id` (optional)
      Type: any
    
    - `subject` (optional)
      Type: any
    
    - `submessages` (optional)
      Type: any
    
    - `timestamp` (optional)
      Type: any
    
    - `topic_links` (optional)
      Type: any
    
    - `type` (optional)
      Type: any
    
    - `rendered_content` (optional)
      Type: string
      
      The content/body of the message rendered in HTML.
      
      See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
      
    
    Additional properties: false

Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/zulip-outgoing-webhook'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/zulip-outgoing-webhook', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/zulip-outgoing-webhook')
print(response.text)
```
