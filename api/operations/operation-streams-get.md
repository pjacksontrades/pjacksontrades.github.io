# Get all channels

`GET /streams`

Get all channels that the user [has access to](/help/channel-permissions).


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

- `include_public` (query, boolean, optional) - Include all public channels.

  Type: boolean
  
  default: true

- `include_web_public` (query, boolean, optional) - Include all web-public channels.

  Type: boolean
  
  default: false

- `include_subscribed` (query, boolean, optional) - Include all channels that the user is subscribed to.

  Type: boolean
  
  default: true

- `exclude_archived` (query, boolean, optional) - Whether to exclude archived streams from the results.

**Changes**: New in Zulip 10.0 (feature level 315).

  Type: boolean
  
  default: true

- `include_all_active` (query, boolean, optional) - Deprecated parameter to include all channels. The user must
have administrative privileges to use this parameter.

**Changes**: Deprecated in Zulip 10.0 (feature level
356). Clients interacting with newer servers should use
the equivalent `include_all` parameter, which does not
incorrectly hint that this parameter, and not
`exclude_archived`, controls whether archived channels
appear in the response.

  Type: boolean
  
  default: false

- `include_all` (query, boolean, optional) - Include all channels that the user has metadata access to.

For organization administrators, this will be all channels
in the organization, since organization administrators
implicitly have metadata access to all channels.

**Changes**: New in Zulip 10.0 (feature level 356). On older
versions, use `include_all_active`, which this replaces.

  Type: boolean
  
  default: false

- `include_default` (query, boolean, optional) - Include all default channels for the user's realm.

  Type: boolean
  
  default: false

- `include_owner_subscribed` (query, boolean, optional) - If the user is a bot, include all channels that the bot's owner is
subscribed to.

  Type: boolean
  
  default: false

- `include_can_access_content` (query, boolean, optional) - Include all the channels that the user has content access to.

**Changes**: New in Zulip 10.0 (feature level 356).

  Type: boolean
  
  default: false

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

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
    "result": "success",
    "streams": [
      {
        "can_add_subscribers_group": 10,
        "can_remove_subscribers_group": 10,
        "can_subscribe_group": 10,
        "creator_id": null,
        "date_created": 1691057093,
        "description": "A private channel",
        "first_message_id": 18,
        "folder_id": 1,
        "is_recently_active": true,
        "history_public_to_subscribers": false,
        "invite_only": true,
        "is_announcement_only": false,
        "is_archived": false,
        "is_default": false,
        "is_web_public": false,
        "message_retention_days": null,
        "default_push_notifications": false,
        "name": "management",
        "rendered_description": "<p>A private channel</p>",
        "stream_id": 2,
        "stream_post_policy": 1,
        "stream_weekly_traffic": null,
        "subscriber_count": 20
      },
      {
        "can_add_subscribers_group": 9,
        "can_remove_subscribers_group": 9,
        "can_subscribe_group": 10,
        "creator_id": 12,
        "date_created": 1691057093,
        "description": "A default public channel",
        "first_message_id": 21,
        "folder_id": null,
        "is_recently_active": true,
        "history_public_to_subscribers": true,
        "invite_only": false,
        "is_announcement_only": false,
        "is_archived": false,
        "is_default": true,
        "is_web_public": false,
        "message_retention_days": null,
        "default_push_notifications": false,
        "name": "welcome",
        "rendered_description": "<p>A default public channel</p>",
        "stream_id": 1,
        "stream_post_policy": 1,
        "stream_weekly_traffic": null,
        "subscriber_count": 10
      }
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `streams` (optional)
    Type: Array<BasicChannelBase & any>
    
    A list of channel objects with details on the requested channels.
    
    
    Items:
      Type: BasicChannelBase & any
      
      allOf:
        Reference: [BasicChannelBase](/api/models/basicchannelbase.md); Type: BasicChannelBase
        
        Object containing basic details about the channel.
        
      
        Type: any
        
        - `stream_id` (required)
          Type: any
        
        - `name` (required)
          Type: any
        
        - `is_archived` (required)
          Type: any
        
        - `description` (required)
          Type: any
        
        - `date_created` (required)
          Type: any
        
        - `creator_id` (required)
          Type: any; nullable
        
        - `invite_only` (required)
          Type: any
        
        - `rendered_description` (required)
          Type: any
        
        - `is_web_public` (required)
          Type: any
        
        - `stream_post_policy` (required)
          Type: any
        
        - `message_retention_days` (required)
          Type: any; nullable
        
        - `default_push_notifications` (required)
          Type: any
        
        - `history_public_to_subscribers` (required)
          Type: any
        
        - `topics_policy` (optional)
          Type: any
        
        - `first_message_id` (required)
          Type: any; nullable
        
        - `folder_id` (required)
          Type: any; nullable
        
        - `is_recently_active` (required)
          Type: any
        
        - `is_announcement_only` (required)
          Type: any
        
        - `can_add_subscribers_group` (optional)
          Type: any
        
        - `can_remove_subscribers_group` (required)
          Type: any
        
        - `can_administer_channel_group` (optional)
          Type: any
        
        - `can_delete_any_message_group` (optional)
          Type: any
        
        - `can_delete_own_message_group` (optional)
          Type: any
        
        - `can_move_messages_out_of_channel_group` (optional)
          Type: any
        
        - `can_move_messages_within_channel_group` (optional)
          Type: any
        
        - `can_send_message_group` (optional)
          Type: any
        
        - `can_resolve_topics_group` (optional)
          Type: any
        
        - `can_subscribe_group` (required)
          Type: any
        
        - `can_create_topic_group` (optional)
          Type: any
        
        - `subscriber_count` (required)
          Type: any
        
        - `stream_weekly_traffic` (required)
          Type: integer; nullable
          
          The average number of messages sent to the channel per week, as
          estimated based on recent weeks, rounded to the nearest integer.
          
          If `null`, no information is provided on the average traffic.
          This can be because the channel was recently created and there
          is insufficient data to make an estimate, or because the server
          wishes to omit this information for this client, this realm, or
          this endpoint or type of event.
          
          **Changes**: New in Zulip 8.0 (feature level 199). Previously,
          this statistic was available only in subscription objects.
          
        
        - `is_default` (optional)
          Type: boolean
          
          Only present when [`include_default`][include_default]
          parameter is `true`.
          
          Whether the given channel is a
          [default channel](/help/set-default-channels-for-new-users).
          
          [include_default]: /api/get-streams#parameter-include_default
          
        
        Additional properties: false
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/streams?include_public=false&include_web_public=true&include_subscribed=false&exclude_archived=true&include_all_active=true&include_all=true&include_default=true&include_owner_subscribed=true&include_can_access_content=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/streams?include_public=false&include_web_public=true&include_subscribed=false&exclude_archived=true&include_all_active=true&include_all=true&include_default=true&include_owner_subscribed=true&include_can_access_content=true', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/streams?include_public=false&include_web_public=true&include_subscribed=false&exclude_archived=true&include_all_active=true&include_all=true&include_default=true&include_owner_subscribed=true&include_can_access_content=true')
print(response.text)
```
