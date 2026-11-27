# Remove an emoji reaction

`DELETE /messages/{message_id}/reactions`

Remove an [emoji reaction](/help/emoji-reactions) from a message.


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Parameters:

- `message_id` (path, integer, required) - The target message's ID.

  Type: integer

Request body: application/x-www-form-urlencoded

Type: object

- `emoji_name` (optional)
  Type: string
  
  The target emoji's human-readable name.
  
  To find an emoji's name, hover over a message to reveal
  three icons on the right, then click the smiley face icon.
  Images of available reaction emojis appear. Hover over the
  emoji you want, and note that emoji's text name.
  
  
  Example:
  
  ```json
  "octopus"
  ```

- `emoji_code` (optional)
  Reference: [EmojiCode](/api/models/emojicode.md); Type: EmojiCode
  
  A unique identifier, defining the specific emoji codepoint requested,
  within the namespace of the `reaction_type`.
  
  For most API clients, you won't need this, but it's important
  for Zulip apps to handle rare corner cases when
  adding/removing votes on an emoji reaction added previously by
  another user.
  
  If the existing reaction was added when the Zulip server was
  using a previous version of the emoji data mapping between
  Unicode codepoints and human-readable names, sending the
  `emoji_code` in the data for the original reaction allows the
  Zulip server to correctly interpret your upvote as an upvote
  rather than a reaction with a "different" emoji.
  
  
  Example:
  
  ```json
  "1f419"
  ```

- `reaction_type` (optional)
  Reference: [ReactionType](/api/models/reactiontype.md); Type: ReactionType
  
  A string indicating the type of emoji. Each emoji `reaction_type`
  has an independent namespace for values of `emoji_code`.
  
  If an API client is adding/removing a vote on an existing reaction,
  it should pass this parameter using the value the server provided
  for the existing reaction for specificity. Supported values:
  
  - `unicode_emoji` : In this namespace, `emoji_code` will be a
    dash-separated hex encoding of the sequence of Unicode codepoints
    that define this emoji in the Unicode specification.
  
  - `realm_emoji` : In this namespace, `emoji_code` will be the ID of
    the uploaded [custom emoji](/help/custom-emoji).
  
  - `zulip_extra_emoji` : These are special emoji included with Zulip.
    In this namespace, `emoji_code` will be the name of the emoji (e.g.
    "zulip").
  
  **Changes**: In Zulip 3.0 (feature level 2), this parameter became
  optional for [custom emoji](/help/custom-emoji);
  previously, this endpoint assumed `unicode_emoji` if this
  parameter was not specified.
  
  
  Example:
  
  ```json
  "unicode_emoji"
  ```

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

Schema: [JsonSuccess](/api/models/jsonsuccess.md)

allOf:
  Reference: [JsonSuccessBase](/api/models/jsonsuccessbase.md); Type: JsonResponseBase & any
  
  **Changes**: As of Zulip 7.0 (feature level 167), if any
  parameters sent in the request are not supported by this
  endpoint, a successful JSON response will include an
  [`ignored_parameters_unsupported`][ignored_params] array.
  
  A typical successful JSON response may look like:
  
  [ignored_params]: /api/rest-error-handling#ignored-parameters
  

  Type: any
  
  Example:
  
  ```json
  {
    "msg": "",
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response for when the emoji code is invalid:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Invalid emoji code",
      "code": "BAD_REQUEST"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response for when the reaction does not exist.
    
    **Changes**: New in Zulip 8.0 (feature level 193). Previously, this
    error returned the `"BAD_REQUEST"` code.
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Reaction doesn't exist.",
      "code": "REACTION_DOES_NOT_EXIST"
    }
    ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/messages/43/reactions' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'emoji_name=octopus&emoji_code=1f419&reaction_type=unicode_emoji'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/43/reactions', {
  method: 'DELETE',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'emoji_name=octopus&emoji_code=1f419&reaction_type=unicode_emoji',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete(
    'https://example.zulipchat.com/api/v1/messages/43/reactions',
    data='emoji_name=octopus&emoji_code=1f419&reaction_type=unicode_emoji'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
