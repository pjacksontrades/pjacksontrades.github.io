# Get events from an event queue

`GET /events`

This endpoint allows you to receive new events from
[a registered event queue](/api/register-queue).

Long-lived clients should use the
`event_queue_longpoll_timeout_seconds` property returned by
`POST /register` as the client-side HTTP request timeout for
calls to this endpoint. It is guaranteed to be higher than
heartbeat timeout and should be respected by clients to
avoid breaking when heartbeat timeout increases.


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

- `queue_id` (query, string, required) - The ID of an event queue that was previously registered via
`POST /api/v1/register` (see [Register a queue](/api/register-queue)).

  Type: string

- `last_event_id` (query, integer, optional) - The highest event ID in this queue that you've received and
wish to acknowledge. See the [code for
`call_on_each_event`](https://github.com/zulip/python-zulip-api/blob/main/zulip/zulip/__init__.py)
in the [zulip Python
module](https://github.com/zulip/python-zulip-api) for an
example implementation of correctly processing each event
exactly once.

  Type: integer

- `dont_block` (query, boolean, optional) - Set to `true` if the client is requesting a nonblocking reply. If not
specified, the request will block until either a new event is available
or a few minutes have passed, in which case the server will send the
client a heartbeat event.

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
    "queue_id": "fb67bf8a-c031-47cc-84cf-ed80accacda8",
    "events": [
      {
        "id": 0,
        "message": {
          "avatar_url": "https://url/for/othello-bots/avatar",
          "client": "website",
          "content": "I come not, friends, to steal away your hearts.",
          "content_type": "text/x-markdown",
          "display_recipient": "Denmark",
          "id": 12345678,
          "recipient_id": 12314,
          "sender_email": "othello-bot@example.com",
          "sender_full_name": "Othello Bot",
          "sender_id": 13215,
          "sender_realm_str": "example",
          "topic_links": [],
          "timestamp": 1375978403,
          "type": "stream"
        },
        "type": "message"
      },
      {
        "id": 1,
        "message": {
          "avatar_url": "https://url/for/othello-bots/avatar",
          "client": "website",
          "content": "With mirth and laughter let old wrinkles come.",
          "content_type": "text/x-markdown",
          "display_recipient": [
            {
              "email": "hamlet@example.com",
              "full_name": "Hamlet of Denmark",
              "id": 31572
            }
          ],
          "id": 12345679,
          "recipient_id": 18391,
          "sender_email": "othello-bot@example.com",
          "sender_full_name": "Othello Bot",
          "sender_id": 13215,
          "sender_realm_str": "example",
          "subject": "",
          "topic_links": [],
          "timestamp": 1375978404,
          "type": "private"
        },
        "type": "message"
      }
    ],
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
  
  - `events` (optional)
    Type: Array<object | EmojiBase & any & any>
    
    An array of `event` objects (possibly zero-length if `dont_block` is
    set) with IDs newer than `last_event_id`. Event IDs are
    guaranteed to be increasing, but they are not guaranteed to be
    consecutive.
    
    
    Items:
      Type: object | EmojiBase & any & any
      
      oneOf:
        Type: object
        
        Event sent to a user's clients when that user's set of configured
        [alert words](/help/dm-mention-alert-notifications#alert-words) have changed.
        
        
        Example:
        
        ```json
        {
          "type": "alert_words",
          "alert_words": [
            "alert_word"
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["alert_words"]
        
        - `alert_words` (optional)
          Type: Array<string>
          
          An array of strings, where each string is an alert word (or phrase)
          configured by the user.
          
          
          Items:
            Type: string
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when that user's settings have changed.
        
        **Changes**: In Zulip 12.0 (feature level 439), the deprecated, legacy
        `update_display_settings` and `update_global_notifications` event types
        were removed entirely. All clients should be using this event type for
        updates to a user's settings.
        
        New in Zulip 5.0 (feature level 89), replaced and deprecated the
        `update_display_settings` and `update_global_notifications` event types.
        
        
        Example:
        
        ```json
        {
          "type": "user_settings",
          "op": "update",
          "property": "high_contrast_mode",
          "value": false,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["user_settings"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `property` (optional)
          Type: string
          
          Name of the changed setting.
          
        
        - `value` (optional)
          Type: boolean | integer | string
          
          New value of the changed setting.
          
          
          oneOf:
            Type: boolean
          
            Type: integer
          
            Type: string
        
        - `language_name` (optional)
          Type: string
          
          Present only if the setting to be changed is
          `default_language`. Contains the name of the
          new default language in English.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent generally to all users who can access the modified
        user for changes in the set of users or those users metadata.
        
        **Changes**: Prior to Zulip 8.0 (feature level 228), this event
        was sent to all users in the organization.
        
        
        Example:
        
        ```json
        {
          "type": "realm_user",
          "op": "update",
          "person": {
            "avatar_source": "G",
            "avatar_url": "https://secure.gravatar.com/avatar/6d8cad0fd00256e7b40691d27ddfd466?d=identicon&version=3",
            "avatar_url_medium": "https://secure.gravatar.com/avatar/6d8cad0fd00256e7b40691d27ddfd466?d=identicon&s=500&version=3",
            "avatar_version": 3,
            "user_id": 10
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_user"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `person` (optional)
          Type: object
          
          Object containing the changed details of the user.
          It has multiple forms depending on the value changed.
          
          **Changes**: Removed `is_billing_admin` field in Zulip 10.0
          (feature level 363), as it was replaced by the
          `can_manage_billing_group` realm setting.
          
          
          oneOf:
            Type: object
            
            When a user changes their full name.
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of modified user.
              
            
            - `full_name` (optional)
              Type: string
              
              The new full name for the user.
              
            
            Additional properties: false
          
            Type: object
            
            When a user changes their avatar.
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user who is affected by this change.
              
            
            - `avatar_url` (optional)
              Type: string
              
              The URL of the new avatar for the user.
              
            
            - `avatar_source` (optional)
              Type: string
              
              The new avatar data source type for the user. Valid values are:
              
              - "G" = Hosted by Gravatar
              - "J" = Generated using Jdenticon
              - "U" = Uploaded by user
              
              **Changes**: The "J" value is new in Zulip 12.0 (feature level 466).
              
            
            - `avatar_url_medium` (optional)
              Type: string
              
              The new medium-size avatar URL for user.
              
            
            - `avatar_version` (optional)
              Type: integer
              
              The version number for the user's avatar. This is useful
              for cache-busting.
              
            
            Additional properties: false
          
            Type: object
            
            When a user changes their [profile time zone](/help/change-your-timezone).
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of modified user.
              
            
            - `email` (optional)
              Type: string
              
              The Zulip API email of the user.
              
              **Deprecated**: This field will be removed in a future
              release as it is redundant with the `user_id`.
              
              
              deprecated: true
            
            - `timezone` (optional)
              Type: string
              
              The IANA identifier of the new profile time zone for the user.
              
            
            Additional properties: false
          
            Type: object
            
            When the owner of a bot changes.
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user/bot whose owner has changed.
              
            
            - `bot_owner_id` (optional)
              Type: integer
              
              The user ID of the new bot owner.
              
            
            Additional properties: false
          
            Type: object
            
            When the [role](/help/user-roles) of a user changes.
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user affected by this change.
              
            
            - `role` (optional)
              Type: integer
              
              The new [role](/api/roles-and-permissions) of the user.
              
              
              enum: [100,200,300,400,600]
            
            Additional properties: false
          
            Type: object
            
            When the value of a user's delivery email as visible to you changes,
            either due to the email address changing or your access to the user's
            email changing via an update to their `email_address_visibility`
            setting.
            
            **Changes**: Prior to Zulip 7.0 (feature level 163), this event was
            sent only to the affected user, and this event would only be triggered
            by changing the affected user's delivery email.
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user affected by this change.
              
            
            - `delivery_email` (optional)
              Type: string; nullable
              
              The new delivery email of the user.
              
              This value can be `null` if the affected user
              changed their `email_address_visibility` setting
              such that you cannot access their real email.
              
              **Changes**: Before Zulip 7.0 (feature level 163),
              `null` was not a possible value for this event as
              it was only sent to the affected user when their
              email address was changed.
              
            
            Additional properties: false
          
            Type: object
            
            When the user updates one of their custom profile
            fields.
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user affected by this change.
              
            
            - `custom_profile_field` (optional)
              Type: object
              
              Object containing details about the custom
              profile data change.
              
              
              - `id` (optional)
                Type: integer
                
                The ID of the custom profile field which user updated.
                
              
              - `value` (optional)
                Type: string; nullable
                
                User's personal value for this custom profile field,
                or `null` if unset.
                
              
              - `rendered_value` (optional)
                Type: string
                
                The `value` rendered in HTML. Will only be present for
                custom profile field types that support Markdown rendering.
                
                This user-generated HTML content should be rendered
                using the same CSS and client-side security protections
                as are used for message content.
                
                See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
                
              
              Additional properties: false
            
            Additional properties: false
          
            Type: object
            
            When the Zulip API email address of a user changes,
            either due to the user's email address changing, or
            due to changes in the user's
            [email address visibility][help-email-visibility].
            
            [help-email-visibility]: /help/configure-email-visibility
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user affected by this change.
              
            
            - `new_email` (optional)
              Type: string
              
              The new value of `email` for the user. The client
              should update any data structures associated
              with this user to use this new value as the
              user's Zulip API email address.
              
            
            Additional properties: false
          
            Type: object
            
            When a user is deactivated or reactivated. Only
            users who can access the modified user under the
            organization's `can_access_all_users_group` policy
            will receive this event.
            
            Clients receiving a deactivation event should
            remove the user from all user groups in their data
            structures, because deactivated users cannot be
            members of groups.
            
            **Changes**: Prior to Zulip 10.0 (feature level
            303), reactivation events were sent to users who
            could not access the reactivated user due to a
            `can_access_all_users_group` policy. Also,
            previously, Clients were not required to update
            group membership records during user deactivation.
            
            New in Zulip 8.0 (feature level 222). Previously the server
            sent a `realm_user` event with `op` field set to `remove`
            when deactivating a user and a `realm_user` event with `op`
            field set to `add` when reactivating a user.
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user affected by this change.
              
            
            - `is_active` (optional)
              Type: boolean
              
              A boolean describing whether the user account has been deactivated.
              
            
            Additional properties: false
          
            Type: object
            
            When an imported user logs into the organization for
            the first time.
            
            **Changes**: New in Zulip 12.0 (feature level 433).
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user affected by this change.
              
            
            - `is_imported_stub` (optional)
              Type: boolean
              
              This value is always `false`.
            
            Additional properties: false
          
            Type: object
            
            Sent when the `date_joined` value is updated after an
            imported stub user or a user created via the API logs
            in for the first time.
            
            **Changes**: New in Zulip 12.0 (feature level 475).
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user affected by this change.
              
            
            - `date_joined` (optional)
              Type: string
              
              The time when the user logged in to their account
              for the first time.
              
            
            Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when that user's channel subscriptions
        have changed (either the set of subscriptions or their properties).
        
        
        Example:
        
        ```json
        {
          "type": "subscription",
          "op": "add",
          "subscriptions": [
            {
              "name": "test",
              "stream_id": 9,
              "is_archived": false,
              "creator_id": null,
              "description": "",
              "rendered_description": "",
              "invite_only": false,
              "is_web_public": false,
              "stream_post_policy": 1,
              "history_public_to_subscribers": true,
              "first_message_id": null,
              "folder_id": 1,
              "is_recently_active": true,
              "message_retention_days": null,
              "is_announcement_only": false,
              "color": "#76ce90",
              "is_muted": false,
              "pin_to_top": false,
              "web_left_sidebar_topics_order": 0,
              "audible_notifications": null,
              "desktop_notifications": null,
              "email_notifications": null,
              "push_notifications": null,
              "wildcard_mentions_notify": null,
              "in_home_view": true,
              "stream_weekly_traffic": null,
              "can_add_subscribers_group": 2,
              "can_remove_subscribers_group": 2,
              "can_subscribe_group": 2,
              "subscribers": [
                10
              ]
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["subscription"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `subscriptions` (optional)
          Type: Array<Subscription>
          
          A list of dictionaries where each dictionary contains
          information about one of the subscribed channels.
          
          **Changes**: Removed `email_address` field from the dictionary
          in Zulip 8.0 (feature level 226).
          
          Removed `role` field from the dictionary
          in Zulip 6.0 (feature level 133).
          
          
          Items:
            Reference: [Subscription](/api/models/subscription.md); Type: Subscription
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when that user has been unsubscribed
        from one or more channels.
        
        
        Example:
        
        ```json
        {
          "type": "subscription",
          "op": "remove",
          "subscriptions": [
            {
              "name": "test",
              "stream_id": 9
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["subscription"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `subscriptions` (optional)
          Type: Array<object>
          
          A list of dictionaries, where each dictionary contains
          information about one of the newly unsubscribed channels.
          
          
          Items:
            Type: object
            
            Dictionary containing details about the unsubscribed channel.
            
            
            - `stream_id` (optional)
              Type: integer
              
              The ID of the channel.
              
            
            - `name` (optional)
              Type: string
              
              The name of the channel.
              
            
            Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when a property of the user's
        subscription to a channel has been updated. This event is used
        only for personal properties like `is_muted` or `pin_to_top`.
        See the [`stream op: update` event](/api/get-events#stream-update)
        for updates to global properties of a channel.
        
        
        Example:
        
        ```json
        {
          "op": "update",
          "type": "subscription",
          "property": "pin_to_top",
          "value": true,
          "stream_id": 11,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["subscription"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `stream_id` (optional)
          Type: integer
          
          The ID of the channel whose subscription details have changed.
          
        
        - `property` (optional)
          Type: string
          
          The property of the subscription which has changed. For details on the
          various subscription properties that a user can change, see
          [POST /users/me/subscriptions/properties](/api/update-subscription-settings).
          
          Clients should generally handle an unknown property received here without
          crashing, since that will naturally happen when connecting to a Zulip
          server running a new version that adds a new subscription property.
          
          **Changes**: As of Zulip 6.0 (feature level 139), updates to the `is_muted`
          property or the deprecated `in_home_view` property will send two `subscription`
          update events, one for each property, to support clients fully migrating to
          use the `is_muted` property. Prior to this feature level, updates to either
          property only sent one event with the deprecated `in_home_view` property.
          
        
        - `value` (optional)
          Type: integer | boolean | string
          
          The new value of the changed property.
          
          
          oneOf:
            Type: integer
          
            Type: boolean
          
            Type: string
        
        Additional properties: false
      
        Type: object
        
        Event sent when another user subscribes to a channel, or their
        subscription is newly visible to the current user.
        
        When a user subscribes to a channel, the current user will receive this
        event only if they [have permission to see the channel's subscriber
        list](/help/channel-permissions). When the current user gains permission
        to see a given channel's subscriber list, they will receive this event
        for the existing subscriptions to the channel.
        
        **Changes**: Prior to Zulip 8.0 (feature level 220), this event was
        incorrectly not sent to guest users when subscribers to web-public
        channels and subscribed public channels changed.
        
        Prior to Zulip 8.0 (feature level 205), this event was not sent when
        a user gained access to a channel due to their [role
        changing](/help/user-roles).
        
        Prior to Zulip 6.0 (feature level 134), this event was not sent when a
        private channel was made public.
        
        In Zulip 4.0 (feature level 35), the singular `user_id` and `stream_id`
        integers included in this event were replaced with plural `user_ids` and
        `stream_ids` integer arrays.
        
        In Zulip 3.0 (feature level 19), the `stream_id` field was added to
        identify the channel the user subscribed to, replacing the `name` field.
        
        
        Example:
        
        ```json
        {
          "type": "subscription",
          "op": "peer_add",
          "stream_ids": [
            9
          ],
          "user_ids": [
            12
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["subscription"]
        
        - `op` (optional)
          Type: string
          
          enum: ["peer_add"]
        
        - `stream_ids` (optional)
          Type: Array<integer>
          
          The IDs of channels that have new or updated subscriber data.
          
          **Changes**: New in Zulip 4.0 (feature level 35), replacing
          the `stream_id` integer.
          
          
          Items:
            Type: integer
        
        - `user_ids` (optional)
          Type: Array<integer>
          
          The IDs of the users who are newly visible as subscribed to
          the specified channels.
          
          **Changes**: New in Zulip 4.0 (feature level 35), replacing
          the `user_id` integer.
          
          
          Items:
            Type: integer
        
        Additional properties: false
      
        Type: object
        
        Event sent to other users when users have been unsubscribed
        from channels. Sent to all users if the channel is public or to only
        the existing subscribers if the channel is private.
        
        **Changes**: Prior to Zulip 8.0 (feature level 220), this event was
        incorrectly not sent to guest users when subscribers to web-public
        channels and subscribed public channels changed.
        
        In Zulip 4.0 (feature level 35), the singular `user_id` and
        `stream_id` integers included in this event were replaced
        with plural `user_ids` and `stream_ids` integer arrays.
        
        In Zulip 3.0 (feature level 19), the `stream_id` field was
        added to identify the channel the user unsubscribed from,
        replacing the `name` field.
        
        
        Example:
        
        ```json
        {
          "type": "subscription",
          "op": "peer_remove",
          "stream_ids": [
            9
          ],
          "user_ids": [
            12
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["subscription"]
        
        - `op` (optional)
          Type: string
          
          enum: ["peer_remove"]
        
        - `stream_ids` (optional)
          Type: Array<integer>
          
          The IDs of the channels from which the users have been
          unsubscribed from.
          
          When a user is deactivated, the server will send this event
          removing the user's subscriptions before the `realm_user` event
          for the user's deactivation.
          
          **Changes**: Before Zulip 12.0 (feature level 428), this event
          was incorrectly not sent when deactivating a user subscribed to
          archived channels. Clients supporting older server versions and
          maintaining peer subscriber data need to remove all channel
          subscriptions for a user when processing the `realm_user` event
          with `op="remove"`.
          
          **Changes**: Before Zulip 10.0 (feature level 377), this event
          was not sent on user deactivation.
          
          **Changes**: New in Zulip 4.0 (feature level 35), replacing
          the `stream_id` integer.
          
          
          Items:
            Type: integer
        
        - `user_ids` (optional)
          Type: Array<integer>
          
          The IDs of the users who have been unsubscribed.
          
          **Changes**: New in Zulip 4.0 (feature level 35), replacing
          the `user_id` integer.
          
          
          Items:
            Type: integer
        
        Additional properties: false
      
        Type: object
        
        Event type for messages.
        
        **Changes**: In Zulip 3.1 (feature level 26), the
        `sender_short_name` field was removed from message
        objects.
        
        
        Example:
        
        ```json
        {
          "type": "message",
          "message": {
            "id": 31,
            "sender_id": 10,
            "content": "<p>First message ...<a href=\"user_uploads/2/ce/2Xpnnwgh8JWKxBXtTfD6BHKV/zulip.txt\">zulip.txt</a></p>",
            "recipient_id": 23,
            "timestamp": 1594825416,
            "client": "test suite",
            "subject": "test",
            "topic_links": [],
            "is_me_message": false,
            "reactions": [],
            "submessages": [],
            "sender_full_name": "King Hamlet",
            "sender_email": "user10@zulip.testserver",
            "sender_realm_str": "zulip",
            "display_recipient": "Denmark",
            "type": "stream",
            "stream_id": 1,
            "avatar_url": null,
            "content_type": "text/html"
          },
          "flags": [],
          "id": 1
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["message"]
        
        - `message` (optional)
          Reference: [MessagesEvent](/api/models/messagesevent.md); Type: MessagesBase & any
        
        - `flags` (optional)
          Type: Array<string>
          
          The user's [message flags][message-flags] for the message.
          
          Clients should inspect the flags field rather than assuming that
          new messages are unread; [muted users](/api/mute-user), messages
          sent by the current user, and more subtle scenarios can result
          in a new message that the server has already marked as read for
          the user.
          
          **Changes**: In Zulip 8.0 (feature level 224), the `wildcard_mentioned`
          flag was deprecated in favor of the `stream_wildcard_mentioned` and
          `topic_wildcard_mentioned` flags. The `wildcard_mentioned` flag exists
          for backwards compatibility with older clients and equals
          `stream_wildcard_mentioned || topic_wildcard_mentioned`. Clients
          supporting older server versions should treat this field as a previous
          name for the `stream_wildcard_mentioned` flag as topic wildcard mentions
          were not available prior to this feature level.
          
          [message-flags]: /api/update-message-flags#available-flags
          
          
          Items:
            Type: string
        
        - `local_message_id` (optional)
          Type: string
          
          For clients supporting
          [local echo](https://zulip.readthedocs.io/en/latest/subsystems/sending-messages.html#local-echo).
          Only present if [`local_id`](/api/send-message#parameter-local_id) and
          [`queue_id`](/api/send-message#parameter-queue_id) were passed by the
          client when the message was sent to the server.
          
          The same unique string-format identifier chosen by the client to identify
          the locally echoed message (which was the value passed as the `local_id`
          parameter). This lets the client know unambiguously that it should
          replace the locally echoed message, rather than adding this new message
          (which would be correct if the user had sent the new message from another
          device).
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when the user completes the OAuth flow
        for the [Zoom integration](/help/configure-call-provider). Clients need
        to know whether initiating Zoom OAuth is required before creating a Zoom
        call.
        
        
        Example:
        
        ```json
        {
          "type": "has_zoom_token",
          "value": true,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["has_zoom_token"]
        
        - `value` (optional)
          Type: boolean
          
          A boolean specifying whether the user has zoom
          token or not.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when the user completes the OAuth flow for
        the [Webex integration](/help/configure-call-provider). Clients need to
        know whether initiating Webex OAuth flow is required before creating a
        Webex call.
        
        
        Example:
        
        ```json
        {
          "type": "has_webex_token",
          "value": true,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["has_webex_token"]
        
        - `value` (optional)
          Type: boolean
          
          A boolean specifying whether the user has a Webex access token.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when the user completes the OAuth flow
        for the [Google Meet integration](/help/configure-call-provider).
        Clients need to know whether initiating Google Meet OAuth is required
        before creating a Google Meet call.
        
        **Changes**: New in Zulip 13.0 (feature level 514).
        
        
        Example:
        
        ```json
        {
          "type": "has_google_meet_token",
          "value": true,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["has_google_meet_token"]
        
        - `value` (optional)
          Type: boolean
          
          A boolean specifying whether the user has a Google Meet access token.
          
        
        Additional properties: false
      
        Type: object
        
        A simple event sent when the set of invitations changes.
        This event is sent to organization administrators and the creator of
        the changed invitation; this tells clients they need to refetch
        data from `GET /invites` if they are displaying UI containing active
        invitations.
        
        **Changes**: Before Zulip 8.0 (feature level 209), this event was
        only sent to organization administrators.
        
        
        Example:
        
        ```json
        {
          "type": "invites_changed",
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["invites_changed"]
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when a new
        user joins or when a guest user gains access to a user.
        Processing this event is important to being able to display
        basic details on other users given only their ID.
        
        If the current user is a guest whose access to a newly created user
        is limited by a `can_access_all_users_group` policy, and the event
        queue was registered with the `user_list_incomplete` client
        capability, then the event queue will not receive an event for such
        a new user. If a newly created user is inaccessible to the current
        user via such a policy, but the client lacks `user_list_incomplete`
        client capability, then this event will be delivered to the queue,
        with an "Unknown user" object with the usual format but placeholder
        data whose only variable content is the user ID.
        
        **Changes**: Before Zulip 8.0 (feature level 232), the
        `user_list_incomplete` client capability did not exist, and so all
        clients whose access to a new user was prevented by
        `can_access_all_users_group` policy would receive a fake "Unknown
        user" event for such a user.
        
        Starting with Zulip 8.0 (feature level 228),
        this event is also sent when a guest user gains access to
        a user.
        
        
        Example:
        
        ```json
        {
          "type": "realm_user",
          "op": "add",
          "person": {
            "email": "foo@zulip.com",
            "delivery_email": null,
            "user_id": 38,
            "avatar_version": 1,
            "is_admin": false,
            "is_owner": false,
            "is_guest": false,
            "role": 400,
            "is_bot": false,
            "full_name": "full name",
            "timezone": "",
            "is_active": true,
            "date_joined": "2020-07-15T15:04:02.030833+00:00",
            "avatar_url": "https://secure.gravatar.com/avatar/c6b5578d4964bd9c5fae593c6868912a?d=identicon&version=1",
            "profile_data": {},
            "is_imported_stub": false
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_user"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `person` (optional)
          Reference: [User](/api/models/user.md); Type: UserBase & any
        
        Additional properties: false
      
        Type: object
        
        Event sent to guest users when they lose access to a user.
        
        **Changes**: As of Zulip 8.0 (feature level 228), this event is no
        longer deprecated.
        
        In Zulip 8.0 (feature level 222), this event was deprecated and no
        longer sent to clients. Prior to this feature level, it was sent to all
        users in a Zulip organization when a user was deactivated.
        
        
        Example:
        
        ```json
        {
          "type": "realm_user",
          "op": "remove",
          "person": {
            "user_id": 35,
            "full_name": "Foo Bot"
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_user"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `person` (optional)
          Type: object
          
          Object containing details of the deactivated user.
          
          
          - `user_id` (optional)
            Type: integer
            
            The ID of the deactivated user.
            
          
          - `full_name` (optional)
            Type: string
            
            The full name of the user.
            
            **Deprecated**: We expect to remove this field in the future.
            
            
            deprecated: true
          
          Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in an organization when a user comes back
        online after being offline for a while.
        
        In addition to handling these events, a client that wants to
        maintain presence data must poll the [main presence
        endpoint](https://zulip.com/api/get-presence). Most updates to
        presence data, refreshing the timestamps of users who are already
        online, do not appear in the event queue. This design is an
        optimization by allowing those updates to be batched up, because
        there is no urgency in the information that an already-online user
        is still online.
        
        These events are provided because when a user transitions from
        offline to online, that is information the client may want to show
        promptly in the UI to avoid showing a confusing state (for example,
        if the newly-online user sends a message or otherwise demonstrates
        they're online).
        
        If the client supports the `simplified_presence_events` [client
        capability](/api/register-queue#parameter-client_capabilities),
        these events will include the `presences` field, which provides the
        modified user's presence data in the modern format. Clients are
        strongly encouraged to implement this client capability, as legacy
        format support will be removed in a future release.
        
        If the `CAN_ACCESS_ALL_USERS_GROUP_LIMITS_PRESENCE` server-level
        setting is set to `true`, then the event is only sent to users
        who can access the user who came back online.
        
        **Changes**: Prior to Zulip 11.0 (feature level 419), the
        `simplified_presence_events` client capability did not exist.
        Therefore, all events were in the legacy format, and did not
        include the `presences` field.
        
        Prior to Zulip 8.0 (feature level 228), this event was sent to all
        users in the organization.
        
        
        Example:
        
        ```json
        {
          "type": "presence",
          "user_id": 10,
          "email": "user10@zulip.testserver",
          "server_timestamp": 1594825445.3200784,
          "presence": {
            "website": {
              "client": "website",
              "status": "idle",
              "timestamp": 1594825445,
              "pushable": false
            }
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["presence"]
        
        - `presences` (optional)
          Type: object
          
          Only present for clients that support the `simplified_presence_events`
          [client capability](/api/register-queue#parameter-client_capabilities).
          
          A dictionary mapping user IDs to the presence data (modern
          format) for the modified user(s). Clients should support
          updating multiple users in a single event.
          
          **Changes**: New in Zulip 11.0 (feature level 419).
          
          
          Additional properties: 
            Reference: [ModernPresenceFormat](/api/models/modernpresenceformat.md); Type: ModernPresenceFormat
            
            `{user_id}`: Presence data (modern format) for the user with
            the specified ID.
            
        
        - `user_id` (optional)
          Type: integer
          
          Not present for clients that support the `simplified_presence_events`
          [client capability](/api/register-queue#parameter-client_capabilities).
          
          The ID of the modified user.
          
        
        - `email` (optional)
          Type: string
          
          Not present for clients that support the `simplified_presence_events`
          [client capability](/api/register-queue#parameter-client_capabilities).
          
          The Zulip API email of the user.
          
          **Deprecated**: This field will be removed in a future
          release as it is redundant with the `user_id`.
          
          
          deprecated: true
        
        - `server_timestamp` (optional)
          Type: number
          
          Not present for clients that support the `simplified_presence_events`
          [client capability](/api/register-queue#parameter-client_capabilities).
          
          The timestamp of when the Zulip server received the user's
          presence as a UNIX timestamp.
          
        
        - `presence` (optional)
          Type: object
          
          Not present for clients that support the `simplified_presence_events`
          [client capability](/api/register-queue#parameter-client_capabilities).
          
          Object containing the presence data (legacy format) of the modified
          user.
          
          
          Additional properties: 
            Type: object
            
            `{client_name}`: Object containing the details of the user's
            presence.
            
            **Changes**: Starting with Zulip 7.0 (feature level 178), this
            will always be `"website"` as the server no longer stores which
            client submitted presence updates.
            
            Previously, the object key was the client's platform name, for
            example `website` or `ZulipDesktop`.
            
            
            - `client` (optional)
              Type: string
              
              The client's platform name.
              
              **Changes**: Starting with Zulip 7.0 (feature level 178), this
              will always be `"website"` as the server no longer stores which
              client submitted presence updates.
              
            
            - `status` (optional)
              Type: string
              
              The status of the user on this client. Will be either `idle`
              or `active`.
              
              
              enum: ["idle","active"]
            
            - `timestamp` (optional)
              Type: integer
              
              The UNIX timestamp of when this client sent the user's presence
              to the server with the precision of a second.
              
            
            - `pushable` (optional)
              Type: boolean
              
              Whether the client is capable of showing mobile/push notifications
              to the user.
              
              **Changes**: Starting with Zulip 7.0 (feature level 178), this
              will always be `false` as the server no longer stores which
              client submitted presence updates.
              
            
            Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent when a new channel is created to users who can see
        the new channel exists (for private channels, only subscribers and
        organization administrators will receive this event).
        
        This event is also sent when a user gains access to a channel they
        previously [could not access](/help/channel-permissions), such as
        when their [role](/help/user-roles) changes, a
        private channel is made public, or a guest user is subscribed
        to a public (or private) channel.
        
        This event is also sent when a channel is unarchived but only
        to clients that did not declare the `archived_channels` [client
        capability][client-capabilities].
        
        Note that organization administrators who are not subscribed will
        not be able to see content on the channel; just that it exists.
        
        **Changes**: Prior to Zulip 11.0 (feature level 378), this
        event was sent to all the users who could see the channel when it
        was unarchived.
        
        Prior to Zulip 8.0 (feature level 220), this event was incorrectly
        not sent to guest users a web-public channel was created.
        
        Prior to Zulip 8.0 (feature level 205), this event was not sent
        when a user gained access to a channel due to their role changing.
        
        Prior to Zulip 8.0 (feature level 192), this event was not sent
        when guest users gained access to a public channel by being
        subscribed.
        
        Prior to Zulip 6.0 (feature level 134), this event was not sent
        when a private channel was made public.
        
        
        Example:
        
        ```json
        {
          "type": "stream",
          "op": "create",
          "streams": [
            {
              "name": "private",
              "stream_id": 12,
              "is_archived": false,
              "description": "",
              "rendered_description": "",
              "date_created": 1691057093,
              "creator_id": 11,
              "invite_only": true,
              "is_web_public": false,
              "stream_post_policy": 1,
              "history_public_to_subscribers": false,
              "first_message_id": null,
              "folder_id": 1,
              "is_recently_active": true,
              "message_retention_days": null,
              "default_push_notifications": false,
              "is_announcement_only": false,
              "can_add_subscribers_group": 2,
              "can_remove_subscribers_group": 2,
              "can_subscribe_group": 2,
              "stream_weekly_traffic": null,
              "subscriber_count": 0
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["stream"]
        
        - `op` (optional)
          Type: string
          
          enum: ["create"]
        
        - `streams` (optional)
          Type: Array<BasicChannel>
          
          Array of objects, each containing
          details about the newly added channel(s).
          
          
          Items:
            Reference: [BasicChannel](/api/models/basicchannel.md); Type: BasicChannelBase & any
        
        Additional properties: false
      
        Type: object
        
        Event sent when a user loses access to a channel they previously
        [could access](/help/channel-permissions) because they are
        unsubscribed from a private channel or their [role](/help/user-roles)
        has changed.
        
        This event is also sent when a channel is archived but only
        to clients that did not declare the `archived_channels` [client
        capability][client-capabilities].
        
        **Changes**: Prior to Zulip 11.0 (feature level 378), this
        event was sent to all the users who could see the channel when it
        was archived.
        
        Prior to Zulip 8.0 (feature level 205), this event was not sent
        when a user lost access to a channel due to their role changing.
        
        [client-capabilities]: /api/register-queue#parameter-client_capabilities
        
        
        Example:
        
        ```json
        {
          "type": "stream",
          "op": "delete",
          "streams": [
            {
              "stream_id": 1
            },
            {
              "stream_id": 2
            }
          ],
          "stream_ids": [
            1,
            2
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["stream"]
        
        - `op` (optional)
          Type: string
          
          enum: ["delete"]
        
        - `streams` (optional)
          Type: Array<object>
          
          Array of objects, each containing ID of the channel that was deleted.
          
          **Changes**: **Deprecated** in Zulip 10.0 (feature level 343)
          and will be removed in a future release. Previously, these
          objects additionally contained all the standard fields for a
          channel object.
          
          
          deprecated: true
          
          Items:
            Type: object
            
            - `stream_id` (optional)
              Type: integer
              
              ID of the deleted channel.
              
            
            Additional properties: false
        
        - `stream_ids` (optional)
          Type: Array<integer>
          
          Array containing the IDs of the channels that were deleted.
          
          **Changes**: New in Zulip 10.0 (feature level 343). Previously,
          these IDs were available only via the legacy `streams` array.
          
          
          Items:
            Type: integer
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users who can see that a channel exists
        when a property of that channel changes. See
        [GET /streams](/api/get-streams#response) response
        for details on the various properties of a channel.
        
        This event is also sent when archiving or unarchiving a
        channel to all the users who can see that channel exists
        but only to the clients that declared the `archived_channels`
        [client capability][client-capabilities].
        
        **Changes**: Prior to Zulip 11.0 (feature level 378),
        this event was never sent when archiving or unarchiving
        a channel.
        
        Before Zulip 9.0 (feature level 256), this event was never
        sent when the `first_message_id` property of a channel was
        updated because the oldest message that had been sent to it
        changed.
        
        [client-capabilities]: /api/register-queue#parameter-client_capabilities
        
        
        Example:
        
        ```json
        {
          "op": "update",
          "type": "stream",
          "property": "invite_only",
          "value": true,
          "history_public_to_subscribers": true,
          "is_web_public": false,
          "stream_id": 11,
          "name": "test",
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["stream"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `stream_id` (optional)
          Type: integer
          
          The ID of the channel whose details have changed.
          
        
        - `name` (optional)
          Type: string
          
          The name of the channel whose details have changed.
          
        
        - `property` (optional)
          Type: string
          
          The property of the channel which has changed. See
          [GET /streams](/api/get-streams#response) response for details
          on the various properties of a channel.
          
          Clients should handle an "unknown" property received here without
          crashing, since that can happen when connecting to a server running a
          newer version of Zulip with new features.
          
        
        - `value` (optional)
          Type: object | integer | boolean | string
          
          The new value of the changed property.
          
          **Changes**: Starting with Zulip 11.0 (feature level 389),
          this value can be `null` when a channel is removed from the folder.
          
          Starting with Zulip 10.0 (feature level 320), this
          field can be an object for `can_remove_subscribers_group` property,
          which is a [group-setting value][setting-values], when the setting
          is set to a combination of users and groups.
          
          [setting-values]: /api/group-setting-values
          
          
          oneOf:
            Type: object
            
            If an object, it will be a [group-setting value][setting-values] with these fields:
            
            [setting-values]: /api/group-setting-values
            
            
            - `direct_members` (optional)
              Type: Array<integer>
              
              The list of IDs of individual users in the collection of users with this permission.
              
              
              Items:
                Type: integer
            
            - `direct_subgroups` (optional)
              Type: Array<integer>
              
              The list of IDs of the groups in the collection of users with this permission.
              
              
              Items:
                Type: integer
            
            Additional properties: false
          
            Type: integer
          
            Type: boolean
          
            Type: string; nullable
        
        - `rendered_description` (optional)
          Type: string
          
          Note: Only present if the changed property was `description`.
          
          The short description of the channel rendered as HTML, intended to
          be used when displaying the channel description in a UI.
          
          One should use the standard Zulip rendered_markdown CSS when
          displaying this content so that emoji, LaTeX, and other syntax
          work correctly. And any client-side security logic for
          user-generated message content should be applied when displaying
          this HTML as though it were the body of a Zulip message.
          
          See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
          
        
        - `history_public_to_subscribers` (optional)
          Type: boolean
          
          Note: Only present if the changed property was `invite_only`.
          
          Whether the history of the channel is public to its subscribers.
          
          Currently always true for public channels (i.e. `"invite_only": false` implies
          `"history_public_to_subscribers": true`), but clients should not make that
          assumption, as we may change that behavior in the future.
          
        
        - `is_web_public` (optional)
          Type: boolean
          
          Note: Only present if the changed property was `invite_only`.
          
          Whether the channel's history is now readable by web-public spectators.
          
          **Changes**: New in Zulip 5.0 (feature level 71).
          
        
        Additional properties: false
      
        Type: EmojiBase & any & any
        
        Event sent when a reaction is added to a message.
        Sent to all users who were recipients of the message.
        
        
        allOf:
          Reference: [EmojiReactionEvent](/api/models/emojireactionevent.md); Type: EmojiBase & any
        
          Type: any
          
          Example:
          
          ```json
          {
            "type": "reaction",
            "op": "add",
            "user_id": 10,
            "message_id": 32,
            "emoji_name": "tada",
            "emoji_code": "1f389",
            "reaction_type": "unicode_emoji",
            "id": 0
          }
          ```
          
          - `id` (optional)
            Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
            
            The ID of the event. Events appear in increasing order but may not be consecutive.
            
          
          - `type` (optional)
            Type: EventTypeSchema & any
            
            allOf:
              Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
              
              The event's type, relevant both for client-side dispatch and server-side
              filtering by event type in [POST /register](/api/register-queue).
              
            
              Type: any
              
              enum: ["reaction"]
          
          - `op` (optional)
            Type: string
            
            enum: ["add"]
          
          - `message_id` (optional)
            Type: integer
            
            The ID of the message to which a reaction was
            added.
            
          
          - `emoji_code` (optional)
            Type: any
          
          - `emoji_name` (optional)
            Type: any
          
          - `reaction_type` (optional)
            Type: any
          
          - `user_id` (optional)
            Type: any
          
          Additional properties: false
      
        Type: EmojiBase & any & any
        
        Event sent when a reaction is removed from a message.
        Sent to all users who were recipients of the message.
        
        
        allOf:
          Reference: [EmojiReactionEvent](/api/models/emojireactionevent.md); Type: EmojiBase & any
        
          Type: any
          
          Example:
          
          ```json
          {
            "type": "reaction",
            "op": "remove",
            "user_id": 10,
            "message_id": 52,
            "emoji_name": "tada",
            "emoji_code": "1f389",
            "reaction_type": "unicode_emoji",
            "id": 0
          }
          ```
          
          - `id` (optional)
            Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
            
            The ID of the event. Events appear in increasing order but may not be consecutive.
            
          
          - `type` (optional)
            Type: EventTypeSchema & any
            
            allOf:
              Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
              
              The event's type, relevant both for client-side dispatch and server-side
              filtering by event type in [POST /register](/api/register-queue).
              
            
              Type: any
              
              enum: ["reaction"]
          
          - `op` (optional)
            Type: string
            
            enum: ["remove"]
          
          - `message_id` (optional)
            Type: integer
            
            The ID of the message from which the reaction was
            removed.
            
          
          - `emoji_code` (optional)
            Type: any
          
          - `emoji_name` (optional)
            Type: any
          
          - `reaction_type` (optional)
            Type: any
          
          - `user_id` (optional)
            Type: any
          
          Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when the user uploads a new file
        in a Zulip message. Useful to implement live update in UI showing all files
        the current user has uploaded.
        
        
        Example:
        
        ```json
        {
          "type": "attachment",
          "op": "add",
          "attachment": {
            "id": 1,
            "name": "zulip.txt",
            "path_id": "2/ce/2Xpnnwgh8JWKxBXtTfD6BHKV/zulip.txt",
            "size": 6,
            "create_time": 1594825414,
            "message_ids": []
          },
          "upload_space_used": 6,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["attachment"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `attachment` (optional)
          Reference: [Attachment](/api/models/attachment.md); Type: Attachment
          
          Dictionary containing details of a file uploaded by a user.
          
        
        - `upload_space_used` (optional)
          Type: integer
          
          The total size of all files uploaded by in the organization,
          in bytes.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when details of a file that user
        uploaded are changed. Most updates will be changes in the list of
        messages that reference the uploaded file.
        
        
        Example:
        
        ```json
        {
          "type": "attachment",
          "op": "update",
          "attachment": {
            "id": 1,
            "name": "zulip.txt",
            "path_id": "2/ce/2Xpnnwgh8JWKxBXtTfD6BHKV/zulip.txt",
            "size": 6,
            "create_time": 1594825414,
            "message_ids": []
          },
          "upload_space_used": 6,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["attachment"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `attachment` (optional)
          Reference: [Attachment](/api/models/attachment.md); Type: Attachment
          
          Dictionary containing details of a file uploaded by a user.
          
        
        - `upload_space_used` (optional)
          Type: integer
          
          The total size of all files uploaded by in the organization,
          in bytes.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when the user deletes a file
        they had uploaded. Useful primarily for UI showing all the files
        the current user has uploaded.
        
        
        Example:
        
        ```json
        {
          "type": "attachment",
          "op": "remove",
          "attachment": {
            "id": 1
          },
          "upload_space_used": 0,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["attachment"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `attachment` (optional)
          Type: object
          
          Dictionary containing the ID of the deleted attachment.
          
          
          - `id` (optional)
            Type: integer
            
            The ID of the deleted attachment.
            
          
          Additional properties: false
        
        - `upload_space_used` (optional)
          Type: integer
          
          The total size of all files uploaded by in the organization,
          in bytes.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when they [register a device](/api/register-client-device).
        
        Helps clients to live-update the `devices` dictionary
        returned in [`POST /register`](/api/register-queue) response.
        
        **Changes**: New in Zulip 12.0 (feature level 468).
        
        
        Example:
        
        ```json
        {
          "id": 1,
          "type": "device",
          "op": "add",
          "device_id": 1144
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["device"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `device_id` (optional)
          Type: integer
          
          The ID of the new registered device.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when they deregister a device.
        
        Helps clients to live-update the `devices` dictionary
        returned in [`POST /register`](/api/register-queue) response.
        
        **Changes**: New in Zulip 12.0 (feature level 468).
        
        
        Example:
        
        ```json
        {
          "id": 1,
          "type": "device",
          "op": "remove",
          "device_id": 1144
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["device"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `device_id` (optional)
          Type: integer
          
          The ID of the device which deregistered.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when the metadata in the
        `devices` dictionary for the user changes.
        
        Helps clients to live-update the `devices` dictionary
        returned in [`POST /register`](/api/register-queue) response.
        
        Besides `id`, `type`, `op`, and `device_id`, all other fields
        are optional. Only fields whose values needs to be updated are
        included in the event.
        
        **Changes**: New in Zulip 12.0 (feature level 468).
        
        
        Example:
        
        ```json
        {
          "id": 2,
          "type": "device",
          "op": "update",
          "device_id": 12,
          "push_key_id": 57
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["device"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `device_id` (optional)
          Type: integer
          
          The ID of the registered device whose metadata changed.
          
        
        - `push_key_id` (optional)
          Type: integer
          
          ID to reference the encryption key used to encrypt
          push notifications sent to the device.
          
        
        - `push_token_id` (optional)
          Type: string; nullable
          
          ID to reference the token provided by FCM/APNs to the device,
          which is registered to the push bouncer service.
          
          A `null` value means the referenced token expired.
          
        
        - `pending_push_token_id` (optional)
          Type: string; nullable
          
          ID to reference the token provided by FCM/APNs to the device,
          whose registration is in progress to the push bouncer service.
          
          A `null` value means the pending registration succeeded.
          
        
        - `push_token_last_updated_timestamp` (optional)
          Type: integer
          
          The UNIX timestamp for the last time when `pending_push_token_id`
          was set to a new non-null value, in UTC seconds.
          
        
        - `push_registration_error_code` (optional)
          Type: string; nullable
          
          If the push registration failed, a [Zulip API error code](/api/rest-error-handling)
          indicating the type of failure that occurred.
          
          The following error codes have recommended client behavior:
          
          - `"INVALID_BOUNCER_PUBLIC_KEY"` - Inform the user to update app.
          - `"REQUEST_EXPIRED` - Retry with a fresh payload.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent when a submessage is added to a message.
        
        Submessages are an **experimental** API used for widgets such as the
        `/poll` widget in Zulip.
        
        
        Example:
        
        ```json
        {
          "type": "submessage",
          "msg_type": "widget",
          "message_id": 970461,
          "submessage_id": 4737,
          "sender_id": 58,
          "content": "{\"type\":\"vote\",\"key\":\"58,1\",\"vote\":1}",
          "id": 28
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["submessage"]
        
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
          
        
        - `submessage_id` (optional)
          Type: integer
          
          The ID of the submessage.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users who can access the modified
        user when the status of a user changes.
        
        **Changes**: Prior to Zulip 8.0 (feature level 228),
        this event was sent to all users in the organization.
        
        
        Example:
        
        ```json
        {
          "type": "user_status",
          "user_id": 10,
          "away": true,
          "status_text": "out to lunch",
          "emoji_name": "car",
          "emoji_code": "1f697",
          "reaction_type": "unicode_emoji",
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["user_status"]
        
        - `away` (optional)
          Type: boolean
          
          Whether the user has marked themself "away" with this status.
          
          **Changes**: Deprecated in Zulip 6.0 (feature level 148);
          starting with that feature level, `away` is a legacy way to
          access the user's `presence_enabled` setting, with
          `away = !presence_enabled`. To be removed in a future release.
          
          
          deprecated: true
        
        - `status_text` (optional)
          Type: string
          
          The text content of the status message.
          
          This will be `""` for users who set a status without selecting
          or writing a message.
          
        
        - `emoji_name` (optional)
          Type: string
          
          The [emoji name](/api/update-status#parameter-emoji_name) for
          the emoji the user selected for their new status.
          
          This will be `""` for users who set a status without selecting
          an emoji.
          
          **Changes**: New in Zulip 5.0 (feature level 86).
          
        
        - `emoji_code` (optional)
          Type: string
          
          The [emoji code](/api/update-status#parameter-emoji_code) for
          the emoji the user selected for their new status.
          
          This will be `""` for users who set a status without selecting
          an emoji.
          
          **Changes**: New in Zulip 5.0 (feature level 86).
          
        
        - `reaction_type` (optional)
          Type: string
          
          The [emoji type](/api/update-status#parameter-reaction_type) for
          the emoji the user selected for their new status.
          
          This will be `""` for users who set a status without selecting
          an emoji.
          
          **Changes**: New in Zulip 5.0 (feature level 86).
          
          
          enum: ["unicode_emoji","realm_emoji","zulip_extra_emoji"]
        
        - `user_id` (optional)
          Type: integer
          
          The ID of the user whose status changed.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when new custom
        profile field types are configured for that Zulip organization.
        
        
        Example:
        
        ```json
        {
          "type": "custom_profile_fields",
          "fields": [
            {
              "id": 1,
              "name": "Phone number",
              "type": 1,
              "hint": "",
              "field_data": "",
              "order": 1,
              "required": true,
              "editable_by_user": true
            },
            {
              "id": 2,
              "name": "Biography",
              "type": 2,
              "hint": "What are you known for?",
              "field_data": "",
              "order": 2,
              "required": true,
              "editable_by_user": true
            },
            {
              "id": 3,
              "name": "Favorite food",
              "type": 1,
              "hint": "Or drink, if you'd prefer",
              "field_data": "",
              "order": 3,
              "required": false,
              "editable_by_user": true
            },
            {
              "id": 4,
              "name": "Favorite editor",
              "type": 3,
              "hint": "",
              "field_data": "{\"0\":{\"text\":\"Vim\",\"order\":\"1\"},\"1\":{\"text\":\"Emacs\",\"order\":\"2\"}}",
              "order": 4,
              "display_in_profile_summary": true,
              "required": true,
              "editable_by_user": true
            },
            {
              "id": 5,
              "name": "Birthday",
              "type": 4,
              "hint": "",
              "field_data": "",
              "order": 5,
              "required": false,
              "editable_by_user": false
            },
            {
              "id": 6,
              "name": "Favorite website",
              "type": 5,
              "hint": "Or your personal blog's URL",
              "field_data": "",
              "order": 6,
              "display_in_profile_summary": true,
              "required": false,
              "editable_by_user": true
            },
            {
              "id": 7,
              "name": "Mentor",
              "type": 6,
              "hint": "",
              "field_data": "",
              "order": 7,
              "required": true,
              "editable_by_user": false
            },
            {
              "id": 8,
              "name": "GitHub",
              "type": 7,
              "hint": "Enter your GitHub username",
              "field_data": "{\"subtype\":\"github\"}",
              "order": 8,
              "required": true,
              "editable_by_user": true,
              "use_for_user_matching": true
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["custom_profile_fields"]
        
        - `fields` (optional)
          Type: Array<CustomProfileField>
          
          An array of dictionaries where each dictionary contains
          details of a single new custom profile field for the Zulip
          organization.
          
          
          Items:
            Reference: [CustomProfileField](/api/models/customprofilefield.md); Type: CustomProfileField
            
            Dictionary containing the details of a custom profile field configured
            for this organization.
            
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when an organization
        administrator changes the organization's configured default channel groups.
        
        Default channel groups are an **experimental** feature that is not yet
        stabilized.
        
        
        Example:
        
        ```json
        {
          "type": "default_stream_groups",
          "default_stream_groups": [
            {
              "name": "group1",
              "id": 2,
              "description": "New description",
              "streams": [
                3,
                1,
                5
              ]
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["default_stream_groups"]
        
        - `default_stream_groups` (optional)
          Type: Array<DefaultChannelGroup>
          
          An array of dictionaries where each dictionary
          contains details about a single default channel group.
          
          
          Items:
            Reference: [DefaultChannelGroup](/api/models/defaultchannelgroup.md); Type: DefaultChannelGroup
            
            Dictionary containing details of a default channel
            group.
            
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when the
        default channels in the organization are changed by an
        organization administrator.
        
        
        Example:
        
        ```json
        {
          "type": "default_streams",
          "default_streams": [
            2,
            3
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["default_streams"]
        
        - `default_streams` (optional)
          Type: Array<integer>
          
          An array of IDs of all the [default channels](/help/set-default-streams-for-new-users)
          in the organization.
          
          **Changes**: Before Zulip 10.0 (feature level 330),
          we sent array of dictionaries where each dictionary
          contained details about a single default stream for
          the Zulip organization.
          
          
          Items:
            Type: integer
        
        Additional properties: false
      
        Type: object
        
        Event sent when a message has been deleted.
        
        Sent to all users who currently are subscribed to the messages'
        recipient. May also be sent to additional users who had access to
        the deleted message, including, in particular, an administrator user
        deleting messages in a channel that they are not subscribed to, but
        have content access to. Clients can thus reliably remove the
        messages from whatever view the administrator was using to delete
        them.
        
        Clients will receive an event of this type for message deletions
        that the client itself initiated if and only if the user previously
        had access to the deleted messages. (Some moderation actions, such
        as deleting all messages sent by a user, allow deleting DMs or
        private channel messages that the acting user cannot themselves
        access. The user will not receive deletion events for such
        inaccessible messages).
        
        This event is also sent when the user loses access to a message,
        such as when it is [moved to a channel][message-move-channel] that
        the user does not [have permission to access][channel-access].
        
        **Changes**: Before Zulip 12.0 (feature level 457), an
        administrator who initiated the deletion of messages that they did
        not have permission to access could theoretically receive this event
        for inaccessible messages. However, no Zulip feature actually
        generated events of that type.
        
        Prior to Zulip 12.0 (feature level 452) messages deleted via a
        message retention policy incorrectly failed to generate
        `delete_message` events.
        
        Before Zulip 9.0 (feature level 274), this event was only sent to
        subscribers of the message's recipient.
        
        Before Zulip 5.0 (feature level 77), events
        for direct messages contained additional `sender_id` and
        `recipient_id` fields.
        
        [message-move-channel]: /help/move-content-to-another-channel
        [channel-access]: /help/channel-permissions
        
        
        Example:
        
        ```json
        {
          "type": "delete_message",
          "message_type": "private",
          "message_id": 37,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["delete_message"]
        
        - `message_ids` (optional)
          Type: Array<integer>
          
          Only present for clients that support the `bulk_message_deletion`
          [client capability][client-capabilities].
          
          A sorted list containing the IDs of the newly deleted messages.
          
          **Changes**: Before Zulip 11.0 (feature level 393), this list was
          not guaranteed to be sorted.
          
          [client-capabilities]: /api/register-queue#parameter-client_capabilities
          
          
          Items:
            Type: integer
        
        - `message_id` (optional)
          Type: integer
          
          Only present for clients that do not support the `bulk_message_deletion`
          [client capability][client-capabilities].
          
          The ID of the newly deleted message.
          
          [client-capabilities]: /api/register-queue#parameter-client_capabilities
          
        
        - `message_type` (optional)
          Type: string
          
          The type of message. Either `"stream"` or `"private"`.
          
          
          enum: ["private","stream"]
        
        - `stream_id` (optional)
          Type: integer
          
          Only present if `message_type` is `"stream"`.
          
          The ID of the channel to which the message was sent.
          
        
        - `topic` (optional)
          Type: string
          
          Only present if `message_type` is `"stream"`.
          
          The topic to which the message was sent.
          
          For clients that don't support the `empty_topic_name` [client capability][client-capabilities],
          if the actual topic name was empty string, this field's value will instead
          be the value of `realm_empty_topic_display_name` found in the
          [`POST /register`](/api/register-queue) response.
          
          **Changes**: Before 10.0 (feature level 334), `empty_topic_name`
          client capability didn't exist and empty string as the topic name for
          channel messages wasn't allowed.
          
          [client-capabilities]: /api/register-queue#parameter-client_capabilities
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when that user's set of
        configured muted topics have changed.
        
        
        Example:
        
        ```json
        {
          "type": "muted_topics",
          "muted_topics": [
            [
              "Denmark",
              "topic",
              1594825442
            ]
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["muted_topics"]
        
        - `muted_topics` (optional)
          Type: Array<Array<string | integer>>
          
          Array of tuples, where each tuple describes a muted topic.
          The first element of the tuple is the channel name in which the topic
          has to be muted, the second element is the topic name to be muted
          and the third element is an integer UNIX timestamp representing
          when the topic was muted.
          
          **Changes**: Deprecated in Zulip 6.0 (feature level
          134). Starting with this version, clients that explicitly
          requested the replacement `user_topic` event type when
          registering their event queue will not receive this legacy
          event type.
          
          Before Zulip 3.0 (feature level 1), the `muted_topics`
          array objects were 2-item tuples and did not include the timestamp
          information for when the topic was muted.
          
          
          deprecated: true
          
          Items:
            Type: Array<string | integer>
            
            Items:
              Type: string | integer
              
              oneOf:
                Type: string
              
                Type: integer
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when the user mutes/unmutes
        a topic, or otherwise modifies their personal per-topic
        configuration.
        
        **Changes**: New in Zulip 6.0 (feature level 134). Previously,
        clients were notified about changes in muted topic
        configuration via the `muted_topics` event type.
        
        
        Example:
        
        ```json
        {
          "id": 1,
          "type": "user_topic",
          "stream_id": 1,
          "topic_name": "topic",
          "last_updated": 1594825442,
          "visibility_policy": 1
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["user_topic"]
        
        - `stream_id` (optional)
          Type: integer
          
          The ID of the channel to which the topic belongs.
          
        
        - `topic_name` (optional)
          Type: string
          
          The name of the topic.
          
          For clients that don't support the `empty_topic_name` [client capability][client-capabilities],
          if the actual topic name is empty string, this field's value will instead
          be the value of `realm_empty_topic_display_name` found in the
          [`POST /register`](/api/register-queue) response.
          
          **Changes**: Before 10.0 (feature level 334), `empty_topic_name`
          client capability didn't exist and empty string as the topic name for
          channel messages wasn't allowed.
          
          [client-capabilities]: /api/register-queue#parameter-client_capabilities
          
        
        - `last_updated` (optional)
          Type: integer
          
          An integer UNIX timestamp representing when the user-topic
          relationship was last changed.
          
        
        - `visibility_policy` (optional)
          Type: integer
          
          An integer indicating the user's visibility
          preferences for the topic, such as whether the topic
          is muted.
          
          - 0 = None. Used to indicate that the user no
            longer has a special visibility policy for this topic.
          - 1 = Muted. Used to record [muted topics](/help/mute-a-topic).
          - 2 = Unmuted. Used to record unmuted topics.
          - 3 = Followed. Used to record [followed topics](/help/follow-a-topic).
          
          **Changes**: In Zulip 7.0 (feature level 219), added followed as
          a visibility policy option.
          
          In Zulip 7.0 (feature level 170), added unmuted as a visibility
          policy option.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when that user's set of
        configured [muted users](/api/mute-user) have changed.
        
        **Changes**: New in Zulip 4.0 (feature level 48).
        
        
        Example:
        
        ```json
        {
          "type": "muted_users",
          "muted_users": [
            {
              "id": 1,
              "timestamp": 1594825442
            },
            {
              "id": 22,
              "timestamp": 1654865392
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["muted_users"]
        
        - `muted_users` (optional)
          Type: Array<object>
          
          A list of dictionaries where each dictionary describes
          a muted user.
          
          
          Items:
            Type: object
            
            Object containing the user ID and timestamp of a muted user.
            
            
            - `id` (optional)
              Type: integer
              
              The ID of the muted user.
              
            
            - `timestamp` (optional)
              Type: integer
              
              An integer UNIX timestamp representing when the user was muted.
              
            
            Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Heartbeat events are sent by the server to avoid
        longpolling connections being affected by networks that
        kill idle HTTP connections.
        
        Clients do not need to do anything to process these
        events, beyond the common `last_event_id` accounting.
        
        
        Example:
        
        ```json
        {
          "type": "heartbeat",
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["heartbeat"]
        
        Additional properties: false
      
        Type: object
        
        Event sent when the set of onboarding steps to show for the current user
        has changed (e.g. because the user dismissed one).
        
        Clients that feature a similar tutorial experience to the Zulip web app
        may want to handle these events.
        
        **Changes**: Before Zulip 8.0 (feature level 233), this event was named
        `hotspots`. Prior to this feature level, one-time notice onboarding
        steps were not supported.
        
        
        Example:
        
        ```json
        {
          "type": "onboarding_steps",
          "onboarding_steps": [
            {
              "type": "one_time_notice",
              "name": "visibility_policy_banner"
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["onboarding_steps"]
        
        - `onboarding_steps` (optional)
          Type: Array<OnboardingStep>
          
          An array of dictionaries where each dictionary contains details about a
          single onboarding step.
          
          **Changes**: Before Zulip 8.0 (feature level 233), this array was named
          `hotspots`. Prior to this feature level, one-time notice onboarding
          steps were not supported, and the `type` field in these objects did not
          exist as all onboarding steps were implicitly hotspots.
          
          
          Items:
            Reference: [OnboardingStep](/api/models/onboardingstep.md); Type: OnboardingStep
            
            Dictionary containing details of a single onboarding step.
            
        
        Additional properties: false
      
        Type: object
        
        Event sent when a message's content, topic and/or
        channel has been edited or when a message's content
        has a rendering update, such as for an
        [inline URL preview][inline-url-previews].
        Sent to all users who had received the original
        message.
        
        [inline-url-previews]: https://zulip.readthedocs.io/en/latest/subsystems/sending-messages.html#inline-url-previews
        
        **Changes**: In Zulip 10.0 (feature level 284), removed the
        `prev_rendered_content_version` field as it is an internal
        server implementation detail not used by any client.
        
        
        Example:
        
        ```json
        {
          "type": "update_message",
          "user_id": 10,
          "edit_timestamp": 1594825451,
          "message_id": 58,
          "stream_name": "Verona",
          "orig_content": "hello",
          "orig_rendered_content": "<p>hello</p>",
          "content": "new content",
          "rendered_content": "<p>new content</p>",
          "is_me_message": false,
          "propagate_mode": "change_all",
          "stream_id": 5,
          "orig_subject": "test",
          "subject": "new_topic",
          "topic_links": [],
          "message_ids": [
            57,
            58
          ],
          "flags": [],
          "rendering_only": false,
          "id": 0
        }
        ```
        
        - `id` (required)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (required)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["update_message"]
        
        - `user_id` (required)
          Type: integer; nullable
          
          The ID of the user who sent the message.
          
          Will be `null` when event is for a rendering update of the original
          message, such as for an [inline URL preview][inline-url-previews].
          
          **Changes**: Prior to Zulip 5.0 (feature level 114), this field was
          omitted for [inline URL preview][inline-url-previews] updates.
          
        
        - `rendering_only` (required)
          Type: boolean
          
          Whether the event only updates the rendered content of the message.
          
          This field should be used by clients to determine if the event
          only provides a rendering update to the message content,
          such as for an [inline URL preview][inline-url-previews].
          When `true`, the event does not reflect a user-generated edit
          and does not modify the message history.
          
          **Changes**: New in Zulip 5.0 (feature level 114). Clients can
          correctly identify these rendering update events prior to this
          feature level by checking whether the `user_id` field was omitted.
          
        
        - `message_id` (required)
          Type: integer
          
          The ID of the message which was edited or updated.
          
          This field should be used to apply content edits to the client's
          cached message history, or to apply rendered content updates.
          
          If the channel or topic was changed, the set of moved messages is
          encoded in the separate `message_ids` field, which is guaranteed
          to include `message_id`.
          
        
        - `message_ids` (required)
          Type: Array<integer>
          
          A sorted list of IDs of messages to which any channel or topic
          changes encoded in this event should be applied.
          
          This list always includes `message_id`, even when there are no
          channel or topic changes to apply.
          
          These messages are guaranteed to have all been previously sent
          to channel `stream_id` with topic `orig_subject`, and have been
          moved to `new_stream_id` with topic `subject` (if those fields
          are present in the event).
          
          Clients processing these events should update all cached message
          history associated with the moved messages (including adjusting
          `unread_msgs` data structures, where the client may not have the
          message itself in its history) to reflect the new channel and
          topic.
          
          Content changes should be applied only to the single message
          indicated by `message_id`.
          
          **Changes**: Before Zulip 11.0 (feature level 393), this list
          was not guaranteed to be sorted.
          
          
          Items:
            Type: integer
        
        - `flags` (required)
          Type: Array<string>
          
          The user's personal [message flags][message-flags] for the
          message with ID `message_id` following the edit.
          
          A client application should compare these to the original flags
          to identify cases where a mention or alert word was added by the
          edit.
          
          **Changes**: In Zulip 8.0 (feature level 224), the `wildcard_mentioned`
          flag was deprecated in favor of the `stream_wildcard_mentioned` and
          `topic_wildcard_mentioned` flags. The `wildcard_mentioned` flag exists
          for backwards compatibility with older clients and equals
          `stream_wildcard_mentioned || topic_wildcard_mentioned`. Clients
          supporting older server versions should treat this field as a previous
          name for the `stream_wildcard_mentioned` flag as topic wildcard mentions
          were not available prior to this feature level.
          
          [message-flags]: /api/update-message-flags#available-flags
          
          
          Items:
            Type: string
        
        - `edit_timestamp` (required)
          Type: integer
          
          The UNIX timestamp when this message edit operation was processed by
          the server, in UTC seconds.
          
          **Changes**: Prior to Zulip 5.0 (feature level 114), this field
          was omitted for [inline URL preview][inline-url-previews] updates.
          
        
        - `stream_name` (optional)
          Type: string
          
          Only present if the message was edited and originally sent to a channel.
          
          The name of the channel that the message was sent to. Clients
          are recommended to use the `stream_id` field instead.
          
        
        - `stream_id` (optional)
          Type: integer
          
          Only present if the message was edited and originally sent to a channel.
          
          The pre-edit channel for all of the messages with IDs in
          `message_ids`.
          
          **Changes**: As of Zulip 5.0 (feature level 112), this field
          is present for all edits to a channel message. Previously, it
          was not present when only the content of the channel message was
          edited.
          
        
        - `new_stream_id` (optional)
          Type: integer
          
          Only present if message(s) were moved to a different channel.
          
          The post-edit channel for all of the messages with IDs in
          `message_ids`.
          
        
        - `propagate_mode` (optional)
          Type: string
          
          Only present if this event moved messages to a different
          topic and/or channel.
          
          The choice the editing user made about which messages should be
          affected by a channel/topic edit:
          
          - `"change_one"`: Just change the one indicated in `message_id`.
          - `"change_later"`: Change messages in the same topic that had
            been sent after this one.
          - `"change_all"`: Change all messages in that topic.
          
          This parameter should be used to decide whether to change
          navigation and compose box state in response to the edit. For
          example, if the user was previously in topic narrow, and the
          topic was edited with `"change_later"` or `"change_all"`, the Zulip
          web app will automatically navigate to the new topic narrow.
          Similarly, a message being composed to the old topic should
          have its recipient changed to the new topic.
          
          This navigation makes it much more convenient to move content
          between topics without disruption or messages continuing
          to be sent to the pre-edit topic by accident.
          
          
          enum: ["change_one","change_later","change_all"]
        
        - `orig_subject` (optional)
          Type: string
          
          Only present if this event moved messages to a different
          topic and/or channel.
          
          The pre-edit topic for all of the messages with IDs in
          `message_ids`.
          
          For clients that don't support the `empty_topic_name` [client capability][client-capabilities],
          if the actual pre-edit topic name is empty string, this field's value will instead
          be the value of `realm_empty_topic_display_name` found in the
          [`POST /register`](/api/register-queue) response.
          
          **Changes**: Before 10.0 (feature level 334), `empty_topic_name`
          client capability didn't exist and empty string as the topic name for
          channel messages wasn't allowed.
          
          [client-capabilities]: /api/register-queue#parameter-client_capabilities
          
        
        - `subject` (optional)
          Type: string
          
          Only present if this event moved messages to a different topic;
          this field will not be present when moving messages to the same
          topic name in a different channel.
          
          The post-edit topic for all of the messages with IDs in
          `message_ids`.
          
          For clients that don't support the `empty_topic_name` [client capability][client-capabilities],
          if the actual post-edit topic name is empty string, this field's value will instead
          be the value of `realm_empty_topic_display_name` found in the
          [`POST /register`](/api/register-queue) response.
          
          **Changes**: Before 10.0 (feature level 334), `empty_topic_name`
          client capability didn't exist and empty string as the topic name for
          channel messages wasn't allowed.
          
          [client-capabilities]: /api/register-queue#parameter-client_capabilities
          
        
        - `topic_links` (optional)
          Type: Array<object>
          
          Only present if this event moved messages to a different topic;
          this field will not be present when moving messages to the same
          topic name in a different channel.
          
          Data on any links to be included in the `topic`
          line (these are generated by
          [custom linkification filter](/help/add-a-custom-linkifier)
          that match content in the message's topic.), corresponding
          to the post-edit topic.
          
          **Changes**: This field contained a list of urls before
          Zulip 4.0 (feature level 46).
          
          New in Zulip 3.0 (feature level 1). Previously, this field
          was called `subject_links`; clients are recommended to
          rename `subject_links` to `topic_links` if present for
          compatibility with older Zulip servers.
          
          
          Items:
            Type: object
            
            - `text` (optional)
              Type: string
              
              The original link text present in the topic.
              
            
            - `url` (optional)
              Type: string
              
              The expanded target url which the link points to.
              
            
            Additional properties: false
        
        - `orig_content` (optional)
          Type: string
          
          Only present if this event changed the message content.
          
          The original content of the message with ID `message_id`
          immediately prior to this edit, in the original [Zulip-flavored Markdown](/help/format-your-message-using-markdown) format.
          
        
        - `orig_rendered_content` (optional)
          Type: string
          
          Only present if this event changed the message content.
          
          The original content of the message with ID `message_id`
          immediately prior to this edit, rendered as HTML.
          
          See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
          
        
        - `content` (optional)
          Type: string
          
          Only present if this event changed the message content or
          updated the message content for an
          [inline URL preview][inline-url-previews].
          
          The new content of the message with ID `message_id`, in the
          original [Zulip-flavored Markdown](/help/format-your-message-using-markdown) format.
          
        
        - `rendered_content` (optional)
          Type: string
          
          Only present if this event changed the message content or
          updated the message content for an
          [inline URL preview][inline-url-previews].
          
          The new content of the message with ID `message_id`,
          rendered in HTML.
          
          See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
          
        
        - `is_me_message` (optional)
          Type: boolean
          
          Only present if this event changed the message content.
          
          Whether the message with ID `message_id` is now a
          [/me status message][status-messages].
          
          [status-messages]: /help/format-your-message-using-markdown#status-messages
          
        
        Additional properties: false
      
        Type: object
        
        Event sent when a user starts typing a message.
        
        Sent to all clients for users who would receive the
        message being typed, with the additional rule that typing
        notifications for channel messages are only sent to clients
        that included `stream_typing_notifications` in their
        [client capabilities][client-capabilities] when registering
        the event queue.
        
        See [POST /typing](/api/set-typing-status) endpoint for more details.
        
        **Changes**: Typing notifications for channel messages are new in
        Zulip 4.0 (feature level 58).
        
        [client-capabilities]: /api/register-queue#parameter-client_capabilities
        
        
        Example:
        
        ```json
        {
          "type": "typing",
          "op": "start",
          "message_type": "direct",
          "sender": {
            "user_id": 10,
            "email": "user10@zulip.testserver"
          },
          "recipients": [
            {
              "user_id": 8,
              "email": "user8@zulip.testserver"
            },
            {
              "user_id": 10,
              "email": "user10@zulip.testserver"
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["typing"]
        
        - `op` (optional)
          Type: string
          
          enum: ["start"]
        
        - `message_type` (optional)
          Type: string
          
          Type of message being composed. Must be `"stream"` or `"direct"`.
          
          **Changes**: In Zulip 8.0 (feature level 215), replaced the
          value `"private"` with `"direct"`.
          
          New in Zulip 4.0 (feature level 58). Previously, all typing
          notifications were implicitly direct messages.
          
          
          enum: ["direct","stream"]
        
        - `sender` (optional)
          Type: object
          
          Object describing the user who is typing the message.
          
          
          - `user_id` (optional)
            Type: integer
            
            The user's ID.
            
          
          - `email` (optional)
            Type: string
            
            The Zulip API email address for the user.
            
          
          Additional properties: false
        
        - `recipients` (optional)
          Type: Array<object>
          
          Only present if `message_type` is `"direct"`.
          
          Array of dictionaries describing the set of users who would be
          recipients of the message being typed. Each dictionary contains
          details about one of the recipients. The sending user is guaranteed
          to appear among the recipients.
          
          
          Items:
            Type: object
            
            Object containing the user ID and Zulip API email of a recipient.
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user.
              
            
            - `email` (optional)
              Type: string
              
              The Zulip API email address for the user.
              
            
            Additional properties: false
        
        - `stream_id` (optional)
          Type: integer
          
          Only present if `message_type` is `"stream"`.
          
          The unique ID of the channel to which message is being typed.
          
          **Changes**: New in Zulip 4.0 (feature level 58). Previously,
          typing notifications were only for direct messages.
          
        
        - `topic` (optional)
          Type: string
          
          Only present if `message_type` is `"stream"`.
          
          Topic within the channel where the message is being typed.
          
          For clients that don't support the `empty_topic_name` [client capability][client-capabilities],
          if the actual topic name is empty string, this field's value will instead
          be the value of `realm_empty_topic_display_name` found in the
          [`POST /register`](/api/register-queue) response.
          
          **Changes**: Before 10.0 (feature level 334), `empty_topic_name`
          client capability didn't exist and empty string as the topic name for
          channel messages wasn't allowed.
          
          New in Zulip 4.0 (feature level 58). Previously, typing notifications
          were only for direct messages.
          
          [client-capabilities]: /api/register-queue#parameter-client_capabilities
          
        
        Additional properties: false
      
        Type: object
        
        Event sent when a user stops typing a message.
        
        Sent to all clients for users who would receive the message
        that was previously being typed, with the additional rule
        that typing notifications for channel messages are only sent to
        clients that included `stream_typing_notifications` in their
        [client capabilities][client-capabilities] when registering
        the event queue.
        
        See [POST /typing](/api/set-typing-status) endpoint for more details.
        
        **Changes**: Typing notifications for channel messages are new in
        Zulip 4.0 (feature level 58).
        
        [client-capabilities]: /api/register-queue#parameter-client_capabilities
        
        
        Example:
        
        ```json
        {
          "type": "typing",
          "op": "stop",
          "message_type": "direct",
          "sender": {
            "user_id": 10,
            "email": "user10@zulip.testserver"
          },
          "recipients": [
            {
              "user_id": 8,
              "email": "user8@zulip.testserver"
            },
            {
              "user_id": 10,
              "email": "user10@zulip.testserver"
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["typing"]
        
        - `op` (optional)
          Type: string
          
          enum: ["stop"]
        
        - `message_type` (optional)
          Type: string
          
          Type of message being composed. Must be `"stream"` or `"direct"`.
          
          **Changes**: In Zulip 8.0 (feature level 215), replaced the
          value `"private"` with `"direct"`.
          
          New in Zulip 4.0 (feature level 58). Previously all typing
          notifications were implicitly direct messages.
          
          
          enum: ["direct","stream"]
        
        - `sender` (optional)
          Type: object
          
          Object describing the user who was previously typing the message.
          
          
          - `user_id` (optional)
            Type: integer
            
            The user's ID.
            
          
          - `email` (optional)
            Type: string
            
            The Zulip API email address for the user.
            
          
          Additional properties: false
        
        - `recipients` (optional)
          Type: Array<object>
          
          Only present if `message_type` is `"direct"`.
          
          Array of dictionaries describing the set of users who would be
          recipients of the message that was previously being typed. Each
          dictionary contains details about one of the recipients. The
          sending user is guaranteed to appear among the recipients.
          
          
          Items:
            Type: object
            
            Object containing the user ID and email of a recipient.
            
            
            - `user_id` (optional)
              Type: integer
              
              The ID of the user.
              
            
            - `email` (optional)
              Type: string
              
              The Zulip API email address for the user.
              
            
            Additional properties: false
        
        - `stream_id` (optional)
          Type: integer
          
          Only present if `message_type` is `"stream"`.
          
          The unique ID of the channel to which message is being typed.
          
          **Changes**: New in Zulip 4.0 (feature level 58). Previously,
          typing notifications were only for direct messages.
          
        
        - `topic` (optional)
          Type: string
          
          Only present if `message_type` is `"stream"`.
          
          Topic within the channel where the message is being typed.
          
          **Changes**: New in Zulip 4.0 (feature level 58). Previously,
          typing notifications were only for direct messages.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent when a user starts editing a message.
        Event sent when a user starts typing in a textarea to edit the
        content of a message. See the [edit message typing notifications
        endpoint](/api/set-typing-status-for-message-edit).
        
        Clients requesting `typing_edit_message` event type that have
        `receives_typing_notifications` enabled will receive this event if
        they would have been notified if the message's content edit were to
        be saved (E.g., because they were a direct message recipient or
        are a subscribe to the channel).
        
        **Changes**: New in Zulip 10.0 (feature level 351). Previously,
        typing notifications were not available when editing messages.
        
        
        Example:
        
        ```json
        {
          "type": "typing_edit_message",
          "op": "start",
          "sender_id": 10,
          "recipient": {
            "type": "direct",
            "user_ids": [
              8,
              10
            ]
          },
          "message_id": 7,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["typing_edit_message"]
        
        - `op` (optional)
          Type: string
          
          enum: ["start"]
        
        - `sender_id` (optional)
          Type: integer
          
          The ID of the user who is typing the edit of the
          message.
          
          Clients should be careful to display this user as the person who
          is typing, not that of the sender of the message, in case a
          collaborative editing feature be might be added in the future.
          
        
        - `message_id` (optional)
          Type: integer
          
          Indicates the message id of the message that is being edited.
          
        
        - `recipient` (optional)
          Type: object
          
          Object containing details about recipients of message edit typing notification.
          
          
          - `type` (optional)
            Type: string
            
            Type of message being composed. Must be `"channel"` or `"direct"`.
            
            
            enum: ["direct","channel"]
          
          - `channel_id` (optional)
            Type: integer
            
            Only present if `type` is `"channel"`.
            
            The unique ID of the channel to which message is being edited.
            
          
          - `topic` (optional)
            Type: string
            
            Only present if `type` is `"channel"`.
            
            Topic within the channel where the message is being edited.
            
          
          - `user_ids` (optional)
            Type: Array<integer>
            
            Present only if `type` is `direct`.
            
            The user IDs of every recipient of this direct message.
            
            
            Items:
              Type: integer
          
          Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent when a user stops typing in a textarea to edit the
        content of a message. See the [edit message typing notifications
        endpoint](/api/set-typing-status-for-message-edit).
        
        Clients requesting `typing_edit_message` event type that have
        `receives_typing_notifications` enabled will receive this event if
        they would have been notified if the message's content edit were to
        be saved (E.g., because they were a direct message recipient or
        are a subscribe to the channel).
        
        **Changes**: New in Zulip 10.0 (feature level 351). Previously,
        typing notifications were not available when editing messages.
        
        
        Example:
        
        ```json
        {
          "type": "typing_edit_message",
          "op": "stop",
          "sender_id": 10,
          "message_id": 31,
          "recipient": {
            "type": "direct",
            "user_ids": [
              8,
              10
            ]
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["typing_edit_message"]
        
        - `op` (optional)
          Type: string
          
          enum: ["stop"]
        
        - `sender_id` (optional)
          Type: integer
          
          The ID of the user who sent the message.
          
        
        - `message_id` (optional)
          Type: integer
          
          Indicates the message id of the message that is being edited.
          
        
        - `recipient` (optional)
          Type: object
          
          Object containing details about recipients of message edit typing notification.
          
          
          - `type` (optional)
            Type: string
            
            Type of message being composed. Must be `"channel"` or `"direct"`.
            
            
            enum: ["direct","channel"]
          
          - `channel_id` (optional)
            Type: integer
            
            Only present if `type` is `"channel"`.
            
            The unique ID of the channel to which message is being edited.
            
          
          - `topic` (optional)
            Type: string
            
            Only present if `type` is `"channel"`.
            
            Topic within the channel where the message is being edited.
            
          
          - `user_ids` (optional)
            Type: Array<integer>
            
            Present only if `type` is `direct`.
            
            The user IDs of every recipient of this direct message.
            
            
            Items:
              Type: integer
          
          Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user when the server finishes fetching the
        [URL embed data](/help/image-video-and-website-previews) for
        content they asked it to render via
        [`POST /messages/render`](/api/render-message) with
        `populate_url_embed_data`, if that changes the rendered
        content.
        
        Because fetching that data can be slow, the render response
        omits what the server did not already have; this event then
        delivers the content re-rendered with the fetched data, so the
        client can live-update what it is displaying. The event is sent
        to all of the user's clients.
        
        Clients should apply `rendered_content` only if `content` still
        matches what they are displaying, since the user may have
        edited it while the data was being fetched.
        
        The server tracks only the user's most recent render with
        `populate_url_embed_data`, across all of their clients.
        Requesting another, from any client, drops an earlier one
        that is still queued or still being fetched, as does leaving
        it queued for several minutes. Clients should therefore not
        expect this event for every render they request.
        
        **Changes**: New in Zulip 13.0 (feature level 513).
        
        
        Example:
        
        ```json
        {
          "type": "url_embed_data",
          "content": "https://example.com/",
          "rendered_content": "<p><a href=\"https://example.com/\">https://example.com/</a></p>\\n<div class=\"message_embed\"><a class=\"message_embed_image\" href=\"https://example.com/\" style=\"background-image: url(&quot;https://example.com/image.png&quot;)\"></a><div class=\"data-container\"><div class=\"message_embed_title\"><a href=\"https://example.com/\" title=\"Example Domain\">Example Domain</a></div><div class=\"message_embed_description\">This domain is for use in documentation examples.</div></div></div>",
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["url_embed_data"]
        
        - `content` (optional)
          Type: string
          
          The raw Markdown content that was re-rendered.
          
        
        - `rendered_content` (optional)
          Type: string
          
          That content re-rendered as HTML, with the fetched URL
          embed data included.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user when [message flags][message-flags] are added
        to messages.
        
        This can reflect a direct user action, or can be the indirect
        consequence of another action. Whatever the cause, if there's a change
        in the set of message flags that the user has for a message, then an
        `update_message_flags` event will be sent with the change. Note
        that this applies when the user already had access to the message, and
        continues to have access to it. When a message newly appears or
        disappears, a [`message`][message-event] or
        [`delete_message`][message-delete] event is sent instead.
        
        Some examples of actions that trigger an `update_message_flags`
        event:
        
        - The `"starred"` flag is added when the user chooses to [star a
          message](/help/star-a-message).
        - The `"read"` flag is added when the user marks messages as read by
          scrolling through them, or uses [Mark all messages as read][all-read]
          on a conversation.
        - The `"read"` flag is added when the user [mutes](/help/mute-a-user) a
          message's sender.
        - The `"read"` flag is added after the user unsubscribes from a channel,
          or messages are moved to a not-subscribed channel, provided the user
          can still access the messages at all. Note a
          [`delete_message`][message-delete] event is sent in the case where the
          user can no longer access the messages.
        
        In some cases, a change in message flags that's caused by another change
        may happen a short while after the original change, rather than
        simultaneously. For example, when messages that were unread are moved to
        a channel where the user is not subscribed, the resulting change in
        message flags (and the corresponding `update_message_flags` event with
        flag `"read"`) may happen later than the message move itself. The delay
        in that example is typically at most a few hundred milliseconds and can
        in rare cases be minutes or longer.
        
        [message-flags]: /api/update-message-flags#available-flags
        [message-event]: /api/get-events#message
        [message-delete]: /api/get-events#delete_message
        [all-read]: /help/marking-messages-as-read#mark-messages-in-multiple-topics-and-channels-as-read
        
        
        Example:
        
        ```json
        {
          "type": "update_message_flags",
          "op": "add",
          "operation": "add",
          "flag": "starred",
          "messages": [
            63
          ],
          "all": false,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["update_message_flags"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `operation` (optional)
          Type: string
          
          Old name for the `op` field in this event type.
          
          **Deprecated** in Zulip 4.0 (feature level 32), and
          replaced by the `op` field.
          
          
          enum: ["add"]
          
          deprecated: true
        
        - `flag` (optional)
          Type: string
          
          The [flag][message-flags] that was added.
          
        
        - `messages` (optional)
          Type: Array<integer>
          
          Array containing the IDs of all messages to which
          the flag was added.
          
          
          Items:
            Type: integer
        
        - `all` (optional)
          Type: boolean
          
          Whether the specified flag was added to all messages.
          This field is only relevant for the `"read"` flag, and
          will be `false` for all other flags.
          
          When `true` for the `"read"` flag, then the `messages`
          array will be empty.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user when [message flags][message-flags] are
        removed from messages.
        
        See the description for the [`update_message_flags` op:
        `add`](/api/get-events#update_message_flags-add) event for
        more details about these events.
        
        [message-flags]: /api/update-message-flags#available-flags
        
        
        Example:
        
        ```json
        {
          "type": "update_message_flags",
          "op": "remove",
          "operation": "remove",
          "flag": "starred",
          "messages": [
            63
          ],
          "message_details": {
            "63": {
              "type": "stream",
              "stream_id": 22,
              "topic": "lunch"
            }
          },
          "all": false,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["update_message_flags"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `operation` (optional)
          Type: string
          
          Old name for the `op` field in this event type.
          
          **Deprecated** in Zulip 4.0 (feature level 32), and
          replaced by the `op` field.
          
          
          enum: ["remove"]
          
          deprecated: true
        
        - `flag` (optional)
          Type: string
          
          The [flag][message-flags] to be removed.
          
        
        - `messages` (optional)
          Type: Array<integer>
          
          Array containing the IDs of the messages from which the flag
          was removed.
          
          
          Items:
            Type: integer
        
        - `all` (optional)
          Type: boolean
          
          Will be `false` for all specified flags.
          
          **Deprecated** and will be removed in a future release.
          
          
          deprecated: true
        
        - `message_details` (optional)
          Type: object
          
          Only present if the specified `flag` is `"read"`.
          
          A set of data structures describing the messages that
          are being marked as unread with additional details to
          allow clients to update the `unread_msgs` data
          structure for these messages (which may not be
          otherwise known to the client).
          
          **Changes**: New in Zulip 5.0 (feature level 121). Previously,
          marking already read messages as unread was not
          supported by the Zulip API.
          
          
          Additional properties: 
            Type: object
            
            `{message_id}`: Object containing details about the
            message with the specified ID.
            
            
            - `type` (required)
              Type: string
              
              The type of this message. Either `"stream"` or `"private"`.
              
              
              enum: ["private","stream"]
            
            - `mentioned` (optional)
              Type: boolean
              
              A flag which indicates whether the message contains a mention
              of the user.
              
              Present only if the message mentions the current user.
              
            
            - `user_ids` (optional)
              Type: Array<integer>
              
              Present only if `type` is `private`.
              
              The user IDs of every recipient of this direct message, excluding yourself.
              Will be the empty list for a message you had sent to only yourself.
              
              
              Items:
                Type: integer
            
            - `stream_id` (optional)
              Type: integer
              
              Present only if `type` is `"stream"`.
              
              The ID of the channel where the message was sent.
              
            
            - `topic` (optional)
              Type: string
              
              Present only if `type` is `"stream"`.
              
              Name of the topic where the message was sent.
              
              For clients that don't support the `empty_topic_name` [client capability][client-capabilities],
              if the actual topic name is empty string, this field's value will instead
              be the value of `realm_empty_topic_display_name` found in the
              [`POST /register`](/api/register-queue) response.
              
              **Changes**: Before 10.0 (feature level 334), `empty_topic_name`
              client capability didn't exist and empty string as the topic name for
              channel messages wasn't allowed.
              
              [client-capabilities]: /api/register-queue#parameter-client_capabilities
              
            
            - `unmuted_stream_msg` (optional)
              Type: boolean
              
              **Deprecated** internal implementation detail. Clients should
              ignore this field as it will be removed in the future.
              
              
              deprecated: true
            
            Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent to users in an organization when a [user group](/help/user-groups) is created.
        
        
        Example:
        
        ```json
        {
          "type": "user_group",
          "op": "add",
          "group": {
            "name": "backend",
            "members": [
              12
            ],
            "creator_id": 9,
            "date_created": 1717484476,
            "description": "Backend team",
            "id": 2,
            "is_system_group": false,
            "can_add_members_group": 16,
            "can_join_group": 16,
            "can_leave_group": 15,
            "can_manage_group": 16,
            "can_mention_group": 11,
            "can_remove_members_group": 16
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["user_group"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `group` (optional)
          Reference: [UserGroup](/api/models/usergroup.md); Type: UserGroup
          
          Object containing the user group's attributes.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization
        when a property of a user group is changed.
        
        For group deactivation and reactivation, this event
        is only sent if `include_deactivated_groups` client
        capability is set to `true`.
        
        Apart from the reactivation event described above,
        for an already deactivated group only the event for
        renaming the group is affected by the
        `include_deactivated_groups` client capability. It
        is not sent to clients with the capability set to
        `false`. Events for other property changes to a
        deactivated group, such as description and permission
        settings, are sent to every client regardless of the
        `include_deactivated_groups` client capability.
        
        This event is also sent when deactivating or reactivating
        a user for settings set to anonymous user groups which the
        user is direct member of. When deactivating the user, event
        is only sent to users who cannot access the deactivated user.
        
        **Changes**: Starting with Zulip 10.0 (feature level 303), this
        event can also be sent when deactivating or reactivating a user.
        
        Prior to Zulip 10.0 (feature level 294), this event was sent to
        all clients when a user group was deactivated.
        
        
        Example:
        
        ```json
        {
          "type": "user_group",
          "op": "update",
          "group_id": 2,
          "data": {
            "description": "Mention this group to get the security team's attention."
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["user_group"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `group_id` (optional)
          Type: integer
          
          The ID of the user group whose details have changed.
          
        
        - `data` (optional)
          Type: object
          
          Dictionary containing the changed details of the user group.
          
          
          - `name` (optional)
            Type: string
            
            The new name of the user group. Only present if the group's name changed.
            
          
          - `description` (optional)
            Type: string
            
            The new description of the group. Only present if the description
            changed.
            
          
          - `can_add_members_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value][setting-values] defining the set of users who
              have permission to add members to this group. Only present if this user
              group permission setting changed.
              
              **Changes**: New in Zulip 10.0 (feature level 305). Previously, this
              permission was controlled by the `can_manage_group` setting.
              
              Will be one of the following:
              
              [setting-values]: /api/group-setting-values
              
          
          - `can_join_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value][setting-values] defining the set of users who
              have permission to join this group. Only present if this user group
              permission setting changed.
              
              **Changes**: New in Zulip 10.0 (feature level 301).
              
              Will be one of the following:
              
              [setting-values]: /api/group-setting-values
              
          
          - `can_leave_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value][setting-values] defining the set of users who
              have permission to leave this group. Only present if this user group
              permission setting changed.
              
              **Changes**: New in Zulip 10.0 (feature level 308).
              
              Will be one of the following:
              
              [setting-values]: /api/group-setting-values
              
          
          - `can_manage_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value][setting-values] defining the set of users who
              have permission to [manage this group][manage-user-groups]. Only present
              if this user group permission setting changed.
              
              **Changes**: New in Zulip 10.0 (feature level 283).
              
              Will be one of the following:
              
              [setting-values]: /api/group-setting-values
              [manage-user-groups]: /help/manage-user-groups
              
          
          - `can_mention_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value][setting-values] defining the set of users who
              have permission to [mention this user group][mentions]. Only present
              if this user group permission setting changed.
              
              **Changes**: Before Zulip 9.0 (feature level 258), this setting was
              always the integer form of a [group-setting value][setting-values].
              
              Before Zulip 8.0 (feature level 198), this setting was named
              `can_mention_group_id`.
              
              New in Zulip 8.0 (feature level 191). Previously, groups could be
              mentioned only if they were not [system groups][system-groups].
              
              Will be one of the following:
              
              [setting-values]: /api/group-setting-values
              [system-groups]: /api/group-setting-values#system-groups
              [mentions]: /help/mention-a-user-or-group
              
          
          - `can_remove_members_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value][setting-values] defining the set of users who
              have permission to remove members from this group. Only present if this
              user group permission setting changed.
              
              **Changes**: New in Zulip 10.0 (feature level 324). Previously, this
              permission was controlled by the `can_manage_group` setting.
              
              Will be one of the following:
              
              [setting-values]: /api/group-setting-values
              
          
          - `deactivated` (optional)
            Type: boolean
            
            Whether the user group is deactivated. Deactivated groups
            cannot be used as a subgroup of another group or used for
            any other purpose.
            
            **Changes**: New in Zulip 10.0 (feature level 290).
            
          
          Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users when users have been added to a user group.
        
        This event is also sent when reactivating a user for all the user
        groups the reactivated user was a member of before being deactivated.
        
        **Changes**: Starting with Zulip 10.0 (feature level 303), this
        event can also be sent when reactivating a user.
        
        
        Example:
        
        ```json
        {
          "type": "user_group",
          "op": "add_members",
          "group_id": 2,
          "user_ids": [
            10
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["user_group"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add_members"]
        
        - `group_id` (optional)
          Type: integer
          
          The ID of the user group with new members.
          
        
        - `user_ids` (optional)
          Type: Array<integer>
          
          Array containing the IDs of the users who have been added
          to the user group.
          
          
          Items:
            Type: integer
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users when users have been removed from
        a user group.
        
        This event is also sent when deactivating a user, for all
        the user groups the deactivated user is a member of, but only
        to the users who cannot access the deactivated user.
        
        **Changes**: Starting with Zulip 10.0 (feature level 303),
        this event can also be sent when deactivating a user.
        
        
        Example:
        
        ```json
        {
          "type": "user_group",
          "op": "remove_members",
          "group_id": 2,
          "user_ids": [
            10
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["user_group"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove_members"]
        
        - `group_id` (optional)
          Type: integer
          
          The ID of the user group whose details have changed.
          
        
        - `user_ids` (optional)
          Type: Array<integer>
          
          Array containing the IDs of the users who have been removed
          from the user group.
          
          
          Items:
            Type: integer
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users when subgroups have been added to
        a user group.
        
        **Changes**: New in Zulip 6.0 (feature level 127).
        
        
        Example:
        
        ```json
        {
          "type": "user_group",
          "op": "add_subgroups",
          "group_id": 2,
          "direct_subgroup_ids": [
            10
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["user_group"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add_subgroups"]
        
        - `group_id` (optional)
          Type: integer
          
          The ID of the user group whose details have changed.
          
        
        - `direct_subgroup_ids` (optional)
          Type: Array<integer>
          
          Array containing the IDs of the subgroups that have been added
          to the user group.
          
          **Changes**: New in Zulip 6.0 (feature level 131).
          Previously, this was called `subgroup_ids`, but
          clients can ignore older events as this feature level
          predates subgroups being fully implemented.
          
          
          Items:
            Type: integer
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users when subgroups have been removed from
        a user group.
        
        **Changes**: New in Zulip 6.0 (feature level 127).
        
        
        Example:
        
        ```json
        {
          "type": "user_group",
          "op": "remove_subgroups",
          "group_id": 2,
          "direct_subgroup_ids": [
            10
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["user_group"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove_subgroups"]
        
        - `group_id` (optional)
          Type: integer
          
          The ID of the user group whose details have changed.
          
        
        - `direct_subgroup_ids` (optional)
          Type: Array<integer>
          
          Array containing the IDs of the subgroups that have been
          removed from the user group.
          
          **Changes**: New in Zulip 6.0 (feature level 131).
          Previously, this was called `subgroup_ids`, but
          clients can ignore older events as this feature level
          predates subgroups being fully implemented.
          
          
          Items:
            Type: integer
        
        Additional properties: false
      
        Type: object
        
        Event sent when a user group is deactivated but only to clients
        with `include_deactivated_groups` client capability set to `false`.
        
        **Changes**: Prior to Zulip 10.0 (feature level 294), this
        event was sent when a user group was deleted.
        
        
        Example:
        
        ```json
        {
          "type": "user_group",
          "op": "remove",
          "group_id": 2,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["user_group"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `group_id` (optional)
          Type: integer
          
          The ID of the group which has been deleted.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when the
        set of configured [linkifiers](/help/add-a-custom-linkifier)
        for the organization has changed.
        
        Processing this event is important for doing Markdown local echo
        correctly.
        
        Clients will not receive this event unless the event queue is
        registered with the client capability
        `{"linkifier_url_template": true}`.
        See [`POST /register`](/api/register-queue#parameter-client_capabilities)
        for how client capabilities can be specified.
        
        **Changes**: Before Zulip 7.0 (feature level 176), the
        `linkifier_url_template` client capability was not required. The
        requirement was added because linkifiers were updated to contain
        a URL template instead of a URL format string, which was not a
        backwards-compatible change.
        
        New in Zulip 4.0 (feature level 54), replacing the deprecated
        `realm_filters` event type.
        
        
        Example:
        
        ```json
        {
          "type": "realm_linkifiers",
          "realm_linkifiers": [
            {
              "pattern": "#(?P<id>[123])",
              "url_template": "https://realm.com/my_realm_filter/{id}",
              "id": 1,
              "example_input": "#1234",
              "reverse_template": "#{id}",
              "alternative_url_templates": [
                "https://realm.com/my_realm_filter/issue/{id}"
              ]
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_linkifiers"]
        
        - `realm_linkifiers` (optional)
          Type: Array<object>
          
          An ordered array of dictionaries where each dictionary contains
          details about a single linkifier.
          
          Clients should always process linkifiers in the order given;
          this is important if the realm has linkifiers with overlapping
          patterns. The order can be modified using [`PATCH
          /realm/linkifiers`](/api/reorder-linkifiers).
          
          
          Items:
            Type: object
            
            - `pattern` (optional)
              Type: string
              
              The [Python regular expression](https://docs.python.org/3/howto/regex.html)
              that represents the pattern that should be linkified by this linkifier.
              
            
            - `url_template` (optional)
              Type: string
              
              The [RFC 6570](https://www.rfc-editor.org/rfc/rfc6570.html) compliant
              URL template to be used for linkifying matches.
              
              **Changes**: New in Zulip 7.0 (feature level 176). This replaced `url_format`,
              which contained a URL format string.
              
            
            - `id` (optional)
              Type: integer
              
              The ID of the linkifier.
              
            
            - `example_input` (optional)
              Type: string; nullable
              
              An example input string that matches the linkifier's pattern.
              This is required for reverse linkifiers.
              
              **Changes**: New in Zulip 12.0 (feature level 471).
              
            
            - `reverse_template` (optional)
              Type: string; nullable
              
              A simple template using `{variable}` for variables that can
              be used to generate the Markdown linkifier syntax, given a
              URL matching the URL template.
              
              `{{ "{{/}}" }}` can be used for literal `{/}` characters.
              
              **Changes**: New in Zulip 12.0 (feature level 471).
              
            
            - `alternative_url_templates` (optional)
              Type: Array<string>
              
              An array of additional [RFC 6570][rfc6570] compliant URL
              template strings that are used for reverse linkification
              (converting pasted URLs to linkifier pattern text). These
              templates have no effect on forward linkification.
              
              [rfc6570]: https://www.rfc-editor.org/rfc/rfc6570.html
              
              **Changes**: New in Zulip 12.0 (feature level e2b257).
              
              
              Items:
                Type: string
            
            Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Legacy event type that is no longer sent to clients. Previously, sent
        to all users in a Zulip organization when the set of configured
        [linkifiers](/help/add-a-custom-linkifier) for the organization was
        changed.
        
        **Changes**: Prior to Zulip 7.0 (feature level 176), this event type
        was sent to clients.
        
        **Deprecated** in Zulip 4.0 (feature level 54), and replaced by the
        `realm_linkifiers` event type, which has a clearer name and format.
        
        
        deprecated: true
        
        Example:
        
        ```json
        {
          "type": "realm_filters",
          "realm_filters": [],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_filters"]
        
        - `realm_filters` (optional)
          Type: Array<Array<integer | string>>
          
          An array of tuples, where each tuple described a linkifier. The first
          element of the tuple was a string regex pattern which represented the
          pattern to be linkified on matching, for example `"#(?P<id>[123])"`.
          The second element was the URL format string that the pattern should be
          linkified with. A URL format string for the above example would be
          `"https://realm.com/my_realm_filter/%(id)s"`. And the third element
          was the ID of the realm filter.
          
          
          Items:
            Type: Array<integer | string>
            
            Items:
              Type: integer | string
              
              oneOf:
                Type: integer
              
                Type: string
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when the
        set of configured [code playgrounds](/help/code-blocks#code-playgrounds)
        for the organization has changed.
        
        **Changes**: New in Zulip 4.0 (feature level 49).
        
        
        Example:
        
        ```json
        {
          "type": "realm_playgrounds",
          "realm_playgrounds": [
            {
              "id": 1,
              "name": "Python playground",
              "pygments_language": "Python",
              "url_template": "https://python.example.com"
            }
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_playgrounds"]
        
        - `realm_playgrounds` (optional)
          Type: Array<RealmPlayground>
          
          An array of dictionaries where each dictionary contains
          data about a single playground entry.
          
          
          Items:
            Reference: [RealmPlayground](/api/models/realmplayground.md); Type: RealmPlayground
            
            Object containing details about a realm playground.
            
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when
        a [custom emoji](/help/custom-emoji) has been added.
        
        Only sent to clients that set the
        `individual_emoji_changes` client capability.
        
        **Changes**: New in Zulip 12.0 (feature level 491),
        replacing half of the functionality of the
        `realm_emoji/update` event.
        
        
        Example:
        
        ```json
        {
          "type": "realm_emoji",
          "op": "add",
          "emoji": {
            "id": "2",
            "name": "my_emoji",
            "source_url": "/user_avatars/2/emoji/images/2.png",
            "still_url": null,
            "deactivated": false,
            "author_id": 11
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_emoji"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `emoji` (optional)
          Reference: [RealmEmoji](/api/models/realmemoji.md); Type: RealmEmoji
          
          Object containing details about an emoji. It has the
          following properties:
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when
        a property of a [custom emoji](/help/custom-emoji) has
        been changed. Only the fields being updated are included
        in the event.
        
        Currently, the only property that can be updated is
        `deactivated`, but this may be extended in the future.
        
        Only sent to clients that set the
        `individual_emoji_changes` client capability.
        
        **Changes**: New in Zulip 12.0 (feature level 491),
        replacing half of the functionality of the
        `realm_emoji/update` event.
        
        
        Example:
        
        ```json
        {
          "type": "realm_emoji",
          "op": "update_one",
          "emoji_id": "2",
          "data": {
            "deactivated": true
          },
          "id": 0
        }
        ```
        
        - `id` (required)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (required)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_emoji"]
        
        - `op` (required)
          Type: string
          
          enum: ["update_one"]
        
        - `emoji_id` (required)
          Type: string
          
          The ID of the custom emoji being updated.
          
        
        - `data` (required)
          Type: object
          
          And object containing the properties that have changed.
          
          
          - `deactivated` (optional)
            Type: boolean
            
            Whether the custom emoji has been deactivated.
            
          
          Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when
        a [custom emoji](/help/custom-emoji) has been updated,
        typically when a new emoji has been added or an old one
        has been deactivated. The event contains all custom emoji
        configured for the organization, not just the updated
        custom emoji.
        
        This legacy event is sent to clients that do not set
        the `individual_emoji_changes` client capability.
        
        **Changes**: Before Zulip 12.0 (feature level
        491), this was the only format of
        `realm_emoji` event sent. Clients should set the
        `individual_emoji_changes` capability and handle
        `realm_emoji/add` and `realm_emoji/edit` events
        instead.
        
        
        Example:
        
        ```json
        {
          "type": "realm_emoji",
          "op": "update",
          "realm_emoji": {
            "1": {
              "id": "1",
              "name": "green_tick",
              "source_url": "/user_avatars/2/emoji/images/1.png",
              "deactivated": false,
              "author_id": 11
            },
            "2": {
              "id": "2",
              "name": "my_emoji",
              "source_url": "/user_avatars/2/emoji/images/2.png",
              "deactivated": true,
              "author_id": 11
            }
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_emoji"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `realm_emoji` (optional)
          Type: object
          
          An object in which keys are RealmEmoji ids, and the
          values describe the custom emoji for that id.
          
          
          Additional properties: 
            Reference: [RealmEmoji](/api/models/realmemoji.md); Type: RealmEmoji
            
            Object containing details about an emoji. It has the
            following properties:
            
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when a new domain has been
        added to the set of [allowed domains for account creation and email
        changes](/help/restrict-account-creation#configuring-email-domain-restrictions).
        
        
        Example:
        
        ```json
        {
          "type": "realm_domains",
          "op": "add",
          "realm_domain": {
            "domain": "zulip.org",
            "allow_subdomains": false
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_domains"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `realm_domain` (optional)
          Type: RealmDomain & any
          
          allOf:
            Reference: [RealmDomain](/api/models/realmdomain.md); Type: RealmDomain
          
            Type: any
            
            Object containing details of the newly added domain.
            
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when the set of
        [allowed domains for account creation and email
        changes](/help/restrict-account-creation#configuring-email-domain-restrictions)
        has changed.
        
        
        Example:
        
        ```json
        {
          "type": "realm_domains",
          "op": "change",
          "realm_domain": {
            "domain": "zulip.org",
            "allow_subdomains": true
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_domains"]
        
        - `op` (optional)
          Type: string
          
          enum: ["change"]
        
        - `realm_domain` (optional)
          Type: RealmDomain & any
          
          allOf:
            Reference: [RealmDomain](/api/models/realmdomain.md); Type: RealmDomain
          
            Type: any
            
            Object containing details of the edited domain.
            
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when a domain has been
        removed from the set of [allowed domains for account creation and email
        changes](/help/restrict-account-creation#configuring-email-domain-restrictions).
        
        
        Example:
        
        ```json
        {
          "type": "realm_domains",
          "op": "remove",
          "domain": "zulip.org",
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_domains"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `domain` (optional)
          Type: string
          
          The domain to be removed.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to organization administrators when the
        status of a public or standard
        [data export](/help/export-your-organization)
        in the organization changes.
        
        
        Example:
        
        ```json
        {
          "type": "realm_export",
          "exports": [
            {
              "id": 107,
              "export_time": 1594825443.656797,
              "acting_user_id": 10,
              "export_url": null,
              "deleted_timestamp": null,
              "failed_timestamp": 1594825444.436336,
              "pending": false,
              "export_from_prior_server": false,
              "export_type": "public"
            }
          ],
          "id": 1
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_export"]
        
        - `exports` (optional)
          Type: Array<RealmExport>
          
          An array of dictionaries where each dictionary contains
          details about a data export of the organization.
          
          **Changes**: Prior to Zulip 10.0 (feature level 304), `export_type`
          parameter was not present as only public data export was supported via API.
          
          
          Items:
            Reference: [RealmExport](/api/models/realmexport.md); Type: RealmExport
            
            Object containing details about a
            [data export](/help/export-your-organization).
            
        
        Additional properties: false
      
        Type: object
        
        Event sent to administrators when the [data export
        consent][help-export-consent] status for a user changes, whether due
        to a user changing their consent preferences or a user being created
        or reactivated (since user creation/activation events do not contain
        these data).
        
        [help-export-consent]: /help/export-your-organization#configure-whether-administrators-can-export-your-private-data
        
        **Changes**: New in Zulip 10.0 (feature level 312). Previously,
        there was not event available to administrators with these data.
        
        
        Example:
        
        ```json
        {
          "type": "realm_export_consent",
          "user_id": 1,
          "consented": true
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_export_consent"]
        
        - `user_id` (optional)
          Type: integer
          
          The ID of the user whose setting was changed.
          
        
        - `consented` (optional)
          Type: boolean
          
          Whether the user has consented for their private data export.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to users who can administer a newly created bot
        user. Clients will also receive a `realm_user` event that
        contains basic details (but not the API key).
        
        The `realm_user` events are sufficient for clients that
        only need to interact with the bot; this `realm_bot` event
        type is relevant only for administering bots.
        
        Only organization administrators and the user who owns the bot will
        receive this event.
        
        
        Example:
        
        ```json
        {
          "type": "realm_bot",
          "op": "add",
          "bot": {
            "user_id": 36,
            "default_sending_stream": null,
            "default_events_register_stream": null,
            "default_all_public_streams": false,
            "services": []
          },
          "id": 1
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_bot"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `bot` (optional)
          Reference: [Bot](/api/models/bot.md); Type: BasicBotBase & any
        
        Additional properties: false
      
        Type: object
        
        Event sent to users who can administer a bot user when the bot is
        configured. Clients may also receive a `realm_user` event that
        for changes in public data about the bot (name, etc.).
        
        The `realm_user` events are sufficient for clients that
        only need to interact with the bot; this `realm_bot` event
        type is relevant only for administering bots.
        
        Only organization administrators and the user who owns the bot will
        receive this event.
        
        **Changes**: Starting from Zulip 12.0 (feature level 474),
        this event is not sent when updating bot's avatar, email, name or
        owner and also when reactivating or deactivating a bot.
        
        Starting from Zulip 12.0 (feature level 474), this event is
        no longer sent when a bot's API key is regenerated. Clients now
        use [`GET /bots/{bot_id}/api_key`](/api/get-bot-api-key) to get
        api key for the bot.
        
        
        Example:
        
        ```json
        {
          "type": "realm_bot",
          "op": "update",
          "bot": {
            "user_id": 37,
            "services": [
              {
                "base_url": "http://hostname.domain2.com",
                "interface": 2,
                "token": "grr8I2APXRmVL0FRTMRYAE4DRPQ5Wlaw"
              }
            ]
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_bot"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `bot` (optional)
          Type: any & BasicBotBase & any
          
          allOf:
            Type: any
            
            Object containing details about the changed bot.
            It contains two properties: the user ID of the bot and
            the property to be changed. The changed property is one
            of the remaining properties listed below.
            
          
            Reference: [BasicBot](/api/models/basicbot.md); Type: BasicBotBase & any
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users when a bot has been deactivated.
        
        **Changes**: Deprecated and no longer sent since Zulip 8.0 (feature level 222).
        
        Previously, this event was sent to all users in a Zulip organization when a
        bot was deactivated.
        
        
        Example:
        
        ```json
        {
          "type": "realm_bot",
          "op": "remove",
          "bot": {
            "user_id": 35,
            "full_name": "Foo Bot"
          },
          "id": 1
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_bot"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `bot` (optional)
          Type: object
          
          Object containing details about the deactivated bot.
          
          
          - `user_id` (optional)
            Type: integer
            
            The user ID of the deactivated bot.
            
          
          - `full_name` (optional)
            Type: string
            
            The full name of the deactivated bot.
            
          
          Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent to the previous owner of a bot when the bot's
        owner is changed, unless the previous owner is an
        organization administrator or is deactivated.
        
        
        Example:
        
        ```json
        {
          "type": "realm_bot",
          "op": "delete",
          "bot": {
            "user_id": 35
          },
          "id": 1
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_bot"]
        
        - `op` (optional)
          Type: string
          
          enum: ["delete"]
        
        - `bot` (optional)
          Type: object
          
          Object containing details about the bot.
          
          
          - `user_id` (optional)
            Type: integer
            
            The user ID of the bot.
            
          
          Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        The simpler of two possible event types sent to all users
        in a Zulip organization when the configuration of the
        organization (realm) has changed.
        
        Often individual settings are migrated from this format to
        the [realm/update_dict](#realm-update_dict) event format when additional realm
        settings are added whose values are coupled to each other
        in some way. The specific values supported by this event
        type are documented in the [realm/update_dict](#realm-update_dict)
        documentation.
        
        A correct client implementation should convert these
        events into the corresponding [realm/update_dict](#realm-update_dict)
        event and then process that.
        
        **Changes**: Removed the `rendered_description` property in
        Zulip 12.0 (feature level 464). It had been briefly present only
        since feature level 462 and can be safely ignored by all clients.
        
        Removed `extra_data` optional property in Zulip 10.0 (feature level 306).
        The `extra_data` used to include an `upload_quota` field when changed
        property was `plan_type`. The server now sends a standard
        `realm/update_dict` event for plan changes.
        
        
        Example:
        
        ```json
        {
          "type": "realm",
          "op": "update",
          "property": "disallow_disposable_email_addresses",
          "value": false,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `property` (optional)
          Type: string
          
          The name of the property that was changed.
          
        
        - `value` (optional)
          Type: string | boolean | integer
          
          The new value of the property.
          
          
          oneOf:
            Type: string
          
            Type: boolean
          
            Type: integer; nullable
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when the
        organization (realm) is deactivated. Its main purpose is to
        flush active longpolling connections so clients can immediately
        show the organization as deactivated.
        
        Clients cannot rely on receiving this event, because they will
        no longer be able to authenticate to the Zulip API due to the
        deactivation, and thus can miss it if they did not have an active
        longpolling connection at the moment of deactivation.
        
        Correct handling of realm deactivations requires that clients
        parse authentication errors from GET /events; if that is done
        correctly, the client can ignore this event type and rely on its
        handling of the `GET /events` request it will do immediately
        after processing this batch of events.
        
        
        Example:
        
        ```json
        {
          "type": "realm",
          "op": "deactivated",
          "realm_id": 2,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm"]
        
        - `op` (optional)
          Type: string
          
          enum: ["deactivated"]
        
        - `realm_id` (optional)
          Type: integer
          
          The ID of the deactivated realm.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to all the users whenever the Zulip server restarts.
        
        Specifically, this event is sent whenever the Tornado process
        for the user is restarted; in particular, this will always happen
        when the Zulip server is upgraded.
        
        Clients should use this event to update their tracking of the
        server's capabilities, and to decide if they wish to get a new
        event queue after a server upgrade. Clients doing so must
        implement a random delay strategy to spread such restarts over 5
        minutes or more to avoid creating a synchronized thundering herd
        effect.
        
        **Changes**: Removed the `immediate` flag, which was only used by
        web clients in development, in Zulip 9.0 (feature level 240).
        
        
        Example:
        
        ```json
        {
          "id": 0,
          "server_generation": 1619334181,
          "type": "restart",
          "zulip_feature_level": 57,
          "zulip_version": "5.0-dev-1650-gc3fd37755f",
          "zulip_merge_base": "5.0-dev-1646-gea6b21cd8c"
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["restart"]
        
        - `zulip_version` (optional)
          Type: string
          
          The Zulip version number, in the format where this appears
          in the [server_settings](/api/get-server-settings) and
          [register](/api/register-queue) responses.
          
          **Changes**: New in Zulip 4.0 (feature level 59).
          
        
        - `zulip_merge_base` (optional)
          Type: string
          
          The Zulip merge base number, in the format where this appears
          in the [server_settings](/api/get-server-settings) and
          [register](/api/register-queue) responses.
          
          **Changes**: New in Zulip 5.0 (feature level 88).
          
        
        - `zulip_feature_level` (optional)
          Type: integer
          
          The [Zulip feature level](/api/changelog) of the server
          after the restart.
          
          Clients should use this to update their tracking of the
          server's capabilities, and may choose to refetch their state
          and create a new event queue when the API feature level has
          changed in a way that the client finds significant. Clients
          choosing to do so must implement a random delay strategy to
          spread such restarts over 5 or more minutes to avoid creating
          a synchronized thundering herd effect.
          
          **Changes**: New in Zulip 4.0 (feature level 59).
          
        
        - `server_generation` (optional)
          Type: integer
          
          The timestamp at which the server started.
          
        
        Additional properties: false
      
        Type: object
        
        An event which signals the official Zulip web/desktop app to update,
        by reloading the page and fetching a new queue; this will generally
        follow a `restart` event. Clients which do not obtain their code
        from the server (e.g. mobile and terminal clients, which store their
        code locally) should ignore this event.
        
        Clients choosing to reload the application must implement a random
        delay strategy to spread such restarts over 5 or more minutes to
        avoid creating a synchronized thundering herd effect.
        
        **Changes**: New in Zulip 9.0 (feature level 240).
        
        
        Example:
        
        ```json
        {
          "id": 0,
          "type": "web_reload_client",
          "immediate": true
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["web_reload_client"]
        
        - `immediate` (optional)
          Type: boolean
          
          Whether the client should fetch a new event queue immediately,
          rather than using a backoff strategy to avoid thundering herds.
          A Zulip development server uses this parameter to reload
          clients immediately.
          
        
        Additional properties: false
      
        Type: object
        
        The more general of two event types that may be used when
        sending an event to all users in a Zulip organization when
        the configuration of the organization (realm) has changed.
        
        Unlike the simpler [realm/update](#realm-update) event format, this
        event type supports multiple properties being changed in a
        single event.
        
        This event is also sent when deactivating or reactivating a user
        for settings set to anonymous user groups which the user is direct
        member of. When deactivating the user, event is only sent to users
        who cannot access the deactivated user.
        
        **Changes**: Starting with Zulip 10.0 (feature level 303), this
        event can also be sent when deactivating or reactivating a user.
        
        In Zulip 7.0 (feature level 163), the realm setting
        `email_address_visibility` was removed. It was replaced by a [user
        setting](/api/update-settings#parameter-email_address_visibility) with
        a [realm user default][user-defaults], with the encoding of different
        values preserved. Clients can support all versions by supporting the
        current API and treating every user as having the realm's
        `email_address_visibility` value.
        
        [user-defaults]: /api/update-realm-user-settings-defaults#parameter-email_address_visibility
        
        
        Example:
        
        ```json
        {
          "type": "realm",
          "op": "update_dict",
          "property": "default",
          "data": {
            "message_content_edit_limit_seconds": 600
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update_dict"]
        
        - `property` (optional)
          Type: string
          
          Always `"default"`. Present for backwards-compatibility with older
          clients that predate the `update_dict` event style.
          
          **Deprecated** and will be removed in a future release.
          
          
          deprecated: true
        
        - `data` (optional)
          Type: object
          
          An object containing the properties that have changed.
          
          **Changes**: In Zulip 10.0 (feature level 316), `edit_topic_policy`
          property was removed and replaced by `can_move_messages_between_topics_group`
          realm setting.
          
          In Zulip 7.0 (feature level 183), the
          `community_topic_editing_limit_seconds` property was removed.
          It was documented as potentially returned as a changed property
          in this event, but in fact it was only ever returned in the
          [`POST /register`](/api/register-queue) response.
          
          Before Zulip 6.0 (feature level 150), on changing any of
          `allow_message_editing`, `message_content_edit_limit_seconds`, or
          `edit_topic_policy` settings, this object included all the three settings
          irrespective of which of these settings were changed. Now, a separate event
          is sent for each changed setting.
          
          
          - `allow_message_editing` (optional)
            Type: boolean
            
            Whether this organization's [message edit policy][config-message-editing]
            allows editing the content of messages.
            
            See [`PATCH /messages/{message_id}`](/api/update-message) for details and
            history of how message editing permissions work.
            
            [config-message-editing]: /help/restrict-message-editing-and-deletion
            
          
          - `authentication_methods` (optional)
            Type: object
            
            Dictionary of authentication method keys mapped to dictionaries that
            describe the properties of the named authentication method for the
            organization - its enabled status and availability for use by the
            organization.
            
            Clients should use this to implement server-settings UI to change which
            methods are enabled for the organization. For authentication UI itself,
            clients should use the pre-authentication metadata returned by
            [`GET /server_settings`](/api/get-server-settings).
            
            **Changes**: In Zulip 9.0 (feature level 243), the values in this
            dictionary were changed. Previously, the values were a simple boolean
            indicating whether the backend is enabled or not.
            
            
            Additional properties: 
              Reference: [RealmAuthenticationMethod](/api/models/realmauthenticationmethod.md); Type: RealmAuthenticationMethod
              
              Dictionary describing the properties of an authentication method for the
              organization - its enabled status and availability for use by the
              organization.
              
          
          - `can_access_all_users_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the
              set of users who are allowed to access all users in the
              organization.
              
              **Changes**: Prior to Zulip 10.0 (feature level 314), this value used
              to be of type integer and did not accept anonymous user groups.
              
              New in Zulip 8.0 (feature level 225).
              
          
          - `can_create_groups` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining
              the set of users who have permission to create user
              groups in this organization.
              
              **Changes**: New in Zulip 10.0 (feature level 299). Previously
              `user_group_edit_policy` field used to control the permission
              to create user groups.
              
          
          - `can_create_bots_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining
              the set of users who have permission to create all types of bot users
              in the organization. See also `can_create_write_only_bots_group`.
              
              **Changes**: New in Zulip 10.0 (feature level 344). Previously, this
              permission was controlled by the enum `bot_creation_policy`. Values
              were 1=Members, 2=Generic bots limited to administrators, 3=Administrators.
              
          
          - `can_create_write_only_bots_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining
              the set of users who have permission to create bot users that
              can only send messages in the organization, i.e. incoming webhooks,
              in addition to the users who are present in `can_create_bots_group`.
              
              **Changes**: New in Zulip 10.0 (feature level 344). Previously, this
              permission was controlled by the enum `bot_creation_policy`. Values
              were 1=Members, 2=Generic bots limited to administrators, 3=Administrators.
              
          
          - `can_create_public_channel_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining
              the set of users who have permission to create public
              channels in this organization.
              
              **Changes**: New in Zulip 9.0 (feature level 264). Previously
              `realm_create_public_stream_policy` field used to control the
              permission to create public channels.
              
          
          - `can_create_private_channel_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining
              the set of users who have permission to create private
              channels in this organization.
              
              **Changes**: New in Zulip 9.0 (feature level 266). Previously
              `realm_create_private_stream_policy` field used to control the
              permission to create private channels.
              
          
          - `can_create_web_public_channel_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining
              the set of users who have permission to create web-public
              channels in this organization.
              
              **Changes**: New in Zulip 10.0 (feature level 280). Previously
              `realm_create_web_public_stream_policy` field used to control
              the permission to create web-public channels.
              
          
          - `can_add_custom_emoji_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to add custom emoji in the organization.
              
              **Changes**: New in Zulip 10.0 (feature level 307). Previously, this
              permission was controlled by the enum `add_custom_emoji_policy`. Values
              were 1=Members, 2=Admins, 3=Full members, 4=Moderators.
              
              Before Zulip 5.0 (feature level 85), the `realm_add_emoji_by_admins_only`
              boolean setting controlled this permission; `true` corresponded to `Admins`,
              and `false` to `Everyone`.
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_add_subscribers_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to add subscribers to channels in the organization.
              
              **Changes**: New in Zulip 10.0 (feature level 341). Previously, this
              permission was controlled by the enum `invite_to_stream_policy`. Values
              were 1=Members, 2=Admins, 3=Full members, 4=Moderators.
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_delete_any_message_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to delete any message in the organization.
              
              **Changes**: New in Zulip 10.0 (feature level 281). Previously, this
              permission was limited to administrators only and was uneditable.
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_delete_own_message_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to delete messages that they have sent in the
              organization.
              
              **Changes**: New in Zulip 10.0 (feature level 291). Previously, this
              permission was controlled by the enum `delete_own_message_policy`. Values
              were 1=Members, 2=Admins, 3=Full members, 4=Moderators, 5=Everyone.
              
              Before Zulip 5.0 (feature level 101), the `allow_message_deleting` boolean
              setting controlled this permission; `true` corresponded to `Everyone`, and
              `false` to `Admins`.
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_set_delete_message_policy_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to change per-channel `can_delete_any_message_group`
              and `can_delete_own_message_group` permission settings. Note that the user
              must be a member of both this group and the `can_administer_channel_group`
              of the channel whose message delete settings they want to change.
              
              Organization administrators can always change these settings of
              every channel.
              
              **Changes**: New in Zulip 11.0 (feature level 407).
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_set_topics_policy_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to change per-channel `topics_policy` setting. Note that
              the user must be a member of both this group and the `can_administer_channel_group`
              of the channel whose `topics_policy` they want to change.
              
              Organization administrators can always change the `topics_policy` setting of
              every channel.
              
              **Changes**: New in Zulip 11.0 (feature level 392).
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_invite_users_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to send email invitations for inviting other users
              to the organization.
              
              **Changes**: New in Zulip 10.0 (feature level 321). Previously, this
              permission was controlled by the enum `invite_to_realm_policy`. Values
              were 1=Members, 2=Admins, 3=Full members, 4=Moderators, 6=Nobody.
              
              Before Zulip 4.0 (feature level 50), the `invite_by_admins_only` boolean
              setting controlled this permission; `true` corresponded to `Admins`, and
              `false` to `Members`.
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_mention_many_users_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to use wildcard mentions in large channels.
              
              All users will receive a warning/reminder when using mentions in large
              channels, even when permitted to do so.
              
              **Changes**: New in Zulip 10.0 (feature level 352). Previously, this
              permission was controlled by the enum `wildcard_mention_policy`.
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_move_messages_between_channels_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to move messages from one channel to another
              in the organization.
              
              **Changes**: New in Zulip 10.0 (feature level 310). Previously, this
              permission was controlled by the enum `move_messages_between_streams_policy`.
              Values were 1=Members, 2=Admins, 3=Full members, 4=Moderators, 6=Nobody.
              
              In Zulip 7.0 (feature level 159), `Nobody` was added as an option to
              `move_messages_between_streams_policy` enum.
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_move_messages_between_topics_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to move messages from one topic to another
              within a channel in the organization.
              
              **Changes**: New in Zulip 10.0 (feature level 316). Previously, this
              permission was controlled by the enum `edit_topic_policy`. Values were
              1=Members, 2=Admins, 3=Full members, 4=Moderators, 5=Everyone, 6=Nobody.
              
              In Zulip 7.0 (feature level 159), `Nobody` was added as an option to
              `edit_topic_policy` enum.
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_resolve_topics_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining
              the set of users who have permission to [resolve topics](/help/resolve-a-topic)
              in the organization.
              
              **Changes**: New in Zulip 10.0 (feature level 367). Previously, permission to
              resolve topics was controlled by the more general
              can_move_messages_between_topics_group permission for moving messages.
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_manage_all_groups` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value](/api/group-setting-values)
              defining the set of users who have permission to
              administer all existing groups in this organization.
              
              **Changes**: Prior to Zulip 10.0 (feature level 305), only users who
              were a member of the group or had the moderator role or above could
              exercise the permission on a given group.
              
              New in Zulip 10.0 (feature level 299). Previously the
              `user_group_edit_policy` field controlled the permission
              to manage user groups. Valid values were as follows:
              
              - 1 = All members can create and edit user groups
              - 2 = Only organization administrators can create and edit
                user groups
              - 3 = Only [full members][calc-full-member] can create and
                edit user groups.
              - 4 = Only organization administrators and moderators can
                create and edit user groups.
              
              [calc-full-member]: /api/roles-and-permissions#determining-if-a-user-is-a-full-member
              
          
          - `can_manage_billing_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to manage plans and billing in the organization.
              
              **Changes**: New in Zulip 10.0 (feature level 363). Previously, only owners
              and users with `is_billing_admin` property set to `true` were allowed to
              manage plans and billing.
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `can_summarize_topics_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the
              set of users who are allowed to use AI summarization.
              
              **Changes**: New in Zulip 10.0 (feature level 350).
              
          
          - `create_multiuse_invite_group` (optional)
            Type: integer | object & any
            
            allOf:
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
            
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the
              set of users who are allowed to create [reusable invitation
              links](/help/invite-new-users#create-a-reusable-invitation-link)
              to the organization.
              
              **Changes**: Prior to Zulip 10.0 (feature level 314), this value used
              to be of type integer and did not accept anonymous user groups.
              
              New in Zulip 8.0 (feature level 209).
              
          
          - `default_avatar_source` (optional)
            Type: string
            
            The avatar data source type for new users.
            
            - "G" = Hosted by Gravatar
            - "J" = Generated using Jdenticon
            
            Note that "U" is not a supported value here, since there is
            no such thing as a "default" user-uploaded avatar.
            
            **Changes**: New in Zulip 12.0 (feature level 456).
            
          
          - `default_code_block_language` (optional)
            Type: string
            
            The default pygments language code to be used for code blocks in this
            organization. If an empty string, no default has been set.
            
            **Changes**: Prior to Zulip 8.0 (feature level 195), a server bug meant
            that both `null` and an empty string could represent that no default was
            set for this realm setting in the [`POST /register`](/api/register-queue)
            response. The documentation for both that endpoint and this event
            incorrectly stated that the only representation for no default language
            was `null`. This event in fact uses the empty string to indicate that no
            default has been set in all server versions.
            
          
          - `default_language` (optional)
            Type: string
            
            The default language for the organization.
            
          
          - `description` (optional)
            Type: string
            
            The description of the organization, used on login and registration pages.
            
          
          - `digest_emails_enabled` (optional)
            Type: boolean
            
            Whether the organization has enabled [weekly digest emails](/help/digest-emails).
            
          
          - `digest_weekday` (optional)
            Type: integer
            
            The day of the week when the organization will send
            its weekly digest email to inactive users.
            
          
          - `direct_message_initiator_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to start a new direct message conversation
              involving other non-bot users. Users who are outside this group and attempt
              to send the first direct message to a given collection of recipient users
              will receive an error, unless all other recipients are bots or the sender.
              
              **Changes**: New in Zulip 9.0 (feature level 270).
              
              Previously, access to send direct messages was controlled by the
              `private_message_policy` realm setting, which supported values of
              1 (enabled) and 2 (disabled).
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `direct_message_permission_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who have permission to fully use direct messages. Users outside
              this group can only send direct messages to conversations where all the
              recipients are in this group, are bots, or are the sender, ensuring that
              every direct message conversation will be visible to at least one user in
              this group.
              
              **Changes**: New in Zulip 9.0 (feature level 270).
              
              Previously, access to send direct messages was controlled by the
              `private_message_policy` realm setting, which supported values of
              1 (enabled) and 2 (disabled).
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `disallow_disposable_email_addresses` (optional)
            Type: boolean
            
            Whether the organization disallows disposable email
            addresses.
            
          
          - `email_changes_disabled` (optional)
            Type: boolean
            
            Whether users are allowed to change their own email address in this
            organization. This is typically disabled for organizations that
            synchronize accounts from LDAP or a similar corporate database.
            
          
          - `enable_read_receipts` (optional)
            Type: boolean
            
            Whether read receipts is enabled in the organization or not.
            
            If disabled, read receipt data will be unavailable to clients, regardless
            of individual users' personal read receipt settings. See also the
            `send_read_receipts` setting within `realm_user_settings_defaults`.
            
            **Changes**: New in Zulip 6.0 (feature level 137).
            
          
          - `emails_restricted_to_domains` (optional)
            Type: boolean
            
            Whether [new users joining](/help/restrict-account-creation#configuring-email-domain-restrictions)
            this organization are required to have an email
            address in one of the `realm_domains` configured for the organization.
            
          
          - `enable_guest_user_dm_warning` (optional)
            Type: boolean
            
            Whether clients should show a warning when a user is composing
            a DM to a guest user in this organization.
            
            **Changes**: New in Zulip 10.0 (feature level 348).
            
          
          - `enable_guest_user_indicator` (optional)
            Type: boolean
            
            Whether clients should display "(guest)" after the names of
            guest users to prominently highlight their status.
            
            **Changes**: New in Zulip 8.0 (feature level 216).
            
          
          - `enable_spectator_access` (optional)
            Type: boolean
            
            Whether web-public channels are enabled in this organization.
            
            Can only be enabled if the `WEB_PUBLIC_STREAMS_ENABLED`
            [server setting][server-settings] is enabled on the Zulip
            server. See also the `can_create_web_public_channel_group`
            realm setting.
            
            [server-settings]: https://zulip.readthedocs.io/en/stable/production/settings.html
            
            **Changes**: New in Zulip 5.0 (feature level 109).
            
          
          - `gif_rating_policy` (optional)
            Type: integer
            
            Maximum rating of the GIFs that will be retrieved by the
            GIPHY and Tenor integrations in this organization.
            
            **Changes**: Before Zulip 12.0 (feature level 453),
            this was called `giphy_rating`.
            
            Before Zulip 12.0 (feature level 442), this was only used
            for the Giphy integration.
            
            New in Zulip 4.0 (feature level 55).
            
          
          - `icon_source` (optional)
            Type: string
            
            String indicating whether the organization's
            [profile icon](/help/create-your-organization-profile) was uploaded
            by a user or is the default. Useful for UI allowing editing the organization's icon.
            
            - "G" means generated by Gravatar (the default).
            - "U" means uploaded by an organization administrator.
            
          
          - `icon_url` (optional)
            Type: string
            
            The URL of the organization's [profile icon](/help/create-your-organization-profile).
            
          
          - `media_preview_size` (optional)
            Type: integer
            
            The organization's policy for the size of image and video
            thumbnails in messages, expressed as a percentage of the
            default height. Currently, only certain values are permitted.
            
            - `100`: 100% height (the default).
            - `150`: 150% height.
            - `200`: 200% height.
            
            **Changes**: New in Zulip 12.0 (feature level 469).
            
            
            enum: [100,150,200]
          
          - `inline_image_preview` (optional)
            Type: boolean
            
            Whether this organization has been configured to enable
            [previews of linked images](/help/image-video-and-website-previews).
            
          
          - `inline_url_embed_preview` (optional)
            Type: boolean
            
            Whether this organization has been configured to enable
            [previews of linked websites](/help/image-video-and-website-previews).
            
          
          - `invite_required` (optional)
            Type: boolean
            
            Whether an invitation is required to join this organization.
            
          
          - `jitsi_server_url` (optional)
            Type: string; nullable
            
            The URL of the custom Jitsi Meet server configured in this organization's
            settings.
            
            `null`, the default, means that the organization is using the server-level
            configuration, `server_jitsi_server_url`.
            
            **Changes**: New in Zulip 8.0 (feature level 212). Previously, this was only
            available as a server-level configuration, and required a server restart to
            change.
            
          
          - `logo_source` (optional)
            Type: string
            
            String indicating whether the organization's
            [profile wide logo](/help/create-your-organization-profile) was uploaded
            by a user or is the default. Useful for UI allowing editing the
            organization's wide logo.
            
            - "D" means the logo is the default Zulip logo.
            - "U" means uploaded by an organization administrator.
            
          
          - `logo_url` (optional)
            Type: string
            
            The URL of the organization's wide logo configured in the
            [organization profile](/help/create-your-organization-profile).
            
          
          - `topics_policy` (optional)
            Type: string
            
            The organization's default policy for sending channel messages to the
            [empty "general chat" topic](/help/general-chat-topic).
            
            - `"allow_empty_topic"`: Channel messages can be sent to the empty topic.
            - `"disable_empty_topic"`: Channel messages cannot be sent to the empty topic.
            
            **Changes**: New in Zulip 11.0 (feature level 392). Previously, this was
            controlled by the boolean realm `mandatory_topics` setting, which is now
            deprecated.
            
            
            enum: ["allow_empty_topic","disable_empty_topic"]
          
          - `mandatory_topics` (optional)
            Type: boolean
            
            Whether [topics are required](/help/require-topics) for messages in this
            organization.
            
            **Changes**: Deprecated in Zulip 11.0 (feature level 392). This is now
            controlled by the realm `topics_policy` setting.
            
            
            deprecated: true
          
          - `max_file_upload_size_mib` (optional)
            Type: integer
            
            The new maximum file size that can be uploaded to this Zulip organization.
            
            **Changes**: New in Zulip 10.0 (feature level 306). Previously, this field of
            the core state did not support being updated via the events system, as it was
            typically hardcoded for a given Zulip installation.
            
          
          - `message_content_allowed_in_email_notifications` (optional)
            Type: boolean
            
            Whether notification emails in this organization are allowed to
            contain Zulip the message content, or simply indicate that a new
            message was sent.
            
          
          - `message_content_delete_limit_seconds` (optional)
            Type: integer; nullable
            
            Messages sent more than this many seconds ago cannot be deleted
            with this organization's
            [message deletion policy](/help/restrict-message-editing-and-deletion).
            
            Will not be 0. A `null` value means no limit: messages can be deleted
            regardless of how long ago they were sent.
            
            **Changes**: No limit was represented using the
            special value `0` before Zulip 5.0 (feature level 100).
            
          
          - `message_content_edit_limit_seconds` (optional)
            Type: integer; nullable
            
            Messages sent more than this many seconds ago cannot be edited
            with this organization's
            [message edit policy](/help/restrict-message-editing-and-deletion).
            
            Will not be `0`. A `null` value means no limit, so messages can be edited
            regardless of how long ago they were sent.
            
            See [`PATCH /messages/{message_id}`](/api/update-message) for details and
            history of how message editing permissions work.
            
            **Changes**: Before Zulip 6.0 (feature level 138), no limit was
            represented using the special value `0`.
            
          
          - `message_edit_history_visibility_policy` (optional)
            Type: string
            
            Which type of message edit history is configured to allow users to
            access [message edit history](/help/view-a-messages-edit-history).
            
            - "all" = All edit history is visible.
            - "moves" = Only moves are visible.
            - "none" = No edit history is visible.
            
            **Changes**: New in Zulip 10.0 (feature level 358), replacing the previous
            `allow_edit_history` boolean setting; `true` corresponds to `all`,
            and `false` to `none`.
            
          
          - `moderation_request_channel_id` (optional)
            Type: integer
            
            The ID of the private channel to which messages flagged by users for
            moderation are sent. Moderators can use this channel to review and
            act on reported content.
            
            Will be `-1` if moderation requests are disabled.
            
            Clients should check whether moderation requests are disabled to
            determine whether to present a "report message" feature in their UI
            within a given organization.
            
            **Changes**: New in Zulip 10.0 (feature level 331). Previously,
            no "report message" features existed in Zulip.
            
          
          - `move_messages_within_stream_limit_seconds` (optional)
            Type: integer; nullable
            
            Messages sent more than this many seconds ago cannot be moved within a
            channel to another topic by users who have permission to do so based on this
            organization's [topic edit policy](/help/restrict-moving-messages). This
            setting does not affect moderators and administrators.
            
            Will not be `0`. A `null` value means no limit, so message topics can be
            edited regardless of how long ago they were sent.
            
            See [`PATCH /messages/{message_id}`](/api/update-message) for details and
            history of how message editing permissions work.
            
            **Changes**: New in Zulip 7.0 (feature level 162). Previously, this time
            limit was always 72 hours for users who were not administrators or
            moderators.
            
          
          - `move_messages_between_streams_limit_seconds` (optional)
            Type: integer; nullable
            
            Messages sent more than this many seconds ago cannot be moved between
            channels by users who have permission to do so based on this organization's
            [message move policy](/help/restrict-moving-messages). This setting does
            not affect moderators and administrators.
            
            Will not be `0`. A `null` value means no limit, so messages can be moved
            regardless of how long ago they were sent.
            
            See [`PATCH /messages/{message_id}`](/api/update-message) for details and
            history of how message editing permissions work.
            
            **Changes**: New in Zulip 7.0 (feature level 162). Previously, there was
            no time limit for moving messages between channels for users with permission
            to do so.
            
          
          - `name` (optional)
            Type: string
            
            The name of the organization, used in login pages etc.
            
          
          - `name_changes_disabled` (optional)
            Type: boolean
            
            Indicates whether users are
            [allowed to change](/help/restrict-name-and-email-changes) their name
            via the Zulip UI in this organization. Typically disabled
            in organizations syncing this type of account information from
            an external user database like LDAP.
            
          
          - `night_logo_source` (optional)
            Type: string
            
            String indicating whether the organization's dark theme
            [profile wide logo](/help/create-your-organization-profile) was uploaded
            by a user or is the default. Useful for UI allowing editing the
            organization's wide logo.
            
            - "D" means the logo is the default Zulip logo.
            - "U" means uploaded by an organization administrator.
            
          
          - `night_logo_url` (optional)
            Type: string
            
            The URL of the organization's dark theme wide-format logo configured in the
            [organization profile](/help/create-your-organization-profile).
            
          
          - `new_stream_announcements_stream_id` (optional)
            Type: integer
            
            The ID of the channel to which automated messages announcing the
            [creation of new channels][new-channel-announce] are sent.
            
            Will be `-1` if such automated messages are disabled.
            
            Since these automated messages are sent by the server, this field is
            primarily relevant to clients containing UI for changing it.
            
            [new-channel-announce]: /help/configure-automated-notices#new-channel-announcements
            
            **Changes**: In Zulip 9.0 (feature level 241), renamed `notifications_stream_id`
            to `new_stream_announcements_stream_id`.
            
          
          - `org_type` (optional)
            Type: integer
            
            The [organization type](/help/organization-type)
            for the realm.
            
            - 0 = Unspecified
            - 10 = Business
            - 20 = Open-source project
            - 30 = Education (non-profit)
            - 35 = Education (for-profit)
            - 40 = Research
            - 50 = Event or conference
            - 60 = Non-profit (registered)
            - 70 = Government
            - 80 = Political group
            - 90 = Community
            - 100 = Personal
            - 1000 = Other
            
            **Changes**: New in Zulip 6.0 (feature level 128).
            
          
          - `plan_type` (optional)
            Type: integer
            
            The plan type of the organization.
            
            - 1 = Self-hosted organization (SELF_HOSTED)
            - 2 = Zulip Cloud free plan (LIMITED)
            - 3 = Zulip Cloud Standard plan (STANDARD)
            - 4 = Zulip Cloud Standard plan, sponsored for free (STANDARD_FREE)
            
          
          - `presence_disabled` (optional)
            Type: boolean
            
            Whether online presence of other users is shown in this
            organization.
            
          
          - `push_notifications_enabled` (optional)
            Type: boolean
            
            Whether push notifications are enabled for this organization. Typically
            `true` for Zulip Cloud and self-hosted realms that have a valid
            registration for the [Mobile push notifications
            service](https://zulip.readthedocs.io/en/latest/production/mobile-push-notifications.html),
            and `false` for self-hosted servers that do not.
            
            **Changes**: New in Zulip 8.0 (feature level 231).
            Previously, this value was never updated via events.
            
          
          - `push_notifications_enabled_end_timestamp` (optional)
            Type: integer; nullable
            
            If the server expects the realm's push notifications access to end at a
            definite time in the future, the time at which this is expected to happen.
            Mobile clients should use this field to display warnings to users when the
            indicated timestamp is near.
            
            **Changes**: New in Zulip 8.0 (feature level 231).
            
          
          - `rendered_description` (optional)
            Type: string
            
            Note: Only present if the changed property was `description`.
            
            The organization description rendered as HTML, intended to
            be used when displaying the organization description in a UI.
            
            One should use the standard Zulip rendered_markdown CSS when
            displaying this content so that emoji, LaTeX, and other syntax
            work correctly. And any client-side security logic for
            user-generated message content should be applied when displaying
            this HTML as though it were the body of a Zulip message.
            
            **Changes**: New in Zulip 12.0 (feature level 464). Previously
            in feature levels 462-463, an `update` event had been sent
            when updating the realm's `description`.
            
          
          - `require_e2ee_push_notifications` (optional)
            Type: boolean
            
            Whether this realm is configured to disallow sending mobile
            push notifications through the legacy mobile push
            notifications APIs. The new API uses end-to-end encryption
            to protect message content and metadata from being
            accessible to the push bouncer service, APNs, and FCM.
            Clients that support the new E2EE API will use it
            automatically regardless of this setting.
            
            If `true`, legacy mobile push notifications will not be
            sent. Only updated version of clients (which support E2EE
            push notifications) will receive push notifications.
            
            **Changes**: In Zulip 12.1 (feature levels 500-501, and 504+), this
            setting now completely disables legacy push notifications
            rather than sending them with redacted content.
            
            New in Zulip 11.0 (feature level 409). Previously,
            this behavior was available only via the
            `PUSH_NOTIFICATION_REDACT_CONTENT` global server setting.
            
          
          - `require_unique_names` (optional)
            Type: boolean
            
            Indicates whether the organization is configured to require users to have
            unique full names. If true, the server will reject attempts to create a
            new user, or change the name of an existing user, where doing so would
            lead to two users whose names are identical modulo case and unicode
            normalization.
            
            **Changes**: New in Zulip 9.0 (feature level 246). Previously, the Zulip
            server could not be configured to enforce unique names.
            
          
          - `send_channel_events_messages` (optional)
            Type: boolean
            
            Indicates whether channel event messages are sent in this organization.
            
            **Changes**: New in Zulip 12.0 (feature level 434). Previously,
            channel events were sent unconditionally.
            
          
          - `send_welcome_emails` (optional)
            Type: boolean
            
            Whether or not this organization is configured to send the standard Zulip
            [welcome emails](/help/disable-welcome-emails) to new users joining the organization.
            
          
          - `signup_announcements_stream_id` (optional)
            Type: integer
            
            The ID of the channel to which automated messages announcing
            that [new users have joined the organization][new-user-announce] are sent.
            
            Will be `-1` if such automated messages are disabled.
            
            Since these automated messages are sent by the server, this field is
            primarily relevant to clients containing UI for changing it.
            
            [new-user-announce]: /help/configure-automated-notices#new-user-announcements
            
            **Changes**: In Zulip 9.0 (feature level 241), renamed
            `signup_notifications_stream_id` to `signup_announcements_stream_id`.
            
          
          - `upload_quota_mib` (optional)
            Type: integer; nullable
            
            The new upload quota for the Zulip organization.
            
            If `null`, there is no limit.
            
            **Changes**: New in Zulip 10.0 (feature level 306). Previously,
            this was present changed via an `upload_quota` field in `extra_data` property
            of [realm/update](#realm-update) event format for `plan_type` events.
            
          
          - `video_chat_provider` (optional)
            Type: integer
            
            The configured [video call provider](/help/configure-call-provider) for the
            organization.
            
            - 0 = None
            - 1 = Jitsi Meet
            - 3 = Zoom (User OAuth integration)
            - 4 = BigBlueButton
            - 5 = Zoom (Server to Server OAuth integration)
            - 6 = Constructor Groups
            - 7 = Nextcloud Talk
            - 8 = Webex (User OAuth integration)
            - 9 = Google Meet (User OAuth integration)
            
            Note that only one of the [Zoom integrations][zoom-video-calls] can
            be configured on a Zulip server.
            
            **Changes**: In Zulip 13.0 (feature level 514),
            added the Google Meet option.
            
            In Zulip 12.0 (feature level 493),
            added the Webex OAuth option.
            
            In Zulip 12.0 (feature level 465), added the
            Nextcloud Talk option.
            
            In Zulip 12.0 (feature level 460), added the
            Constructor Groups option.
            
            In Zulip 10.0 (feature level 353), added the Zoom Server
            to Server OAuth option.
            
            In Zulip 3.0 (feature level 1), added the None option
            to disable video call UI.
            
            [zoom-video-calls]: https://zulip.readthedocs.io/en/latest/production/video-calls.html#zoom
            
          
          - `waiting_period_threshold` (optional)
            Type: integer
            
            Members whose accounts have been created at least this many days ago
            will be treated as [full members][calc-full-member]
            for the purpose of settings that restrict access to new members.
            
            [calc-full-member]: /api/roles-and-permissions#determining-if-a-user-is-a-full-member
            
          
          - `want_advertise_in_communities_directory` (optional)
            Type: boolean
            
            Whether the organization has given permission to be advertised in the
            Zulip [communities directory](/help/communities-directory).
            
            **Changes**: New in Zulip 6.0 (feature level 129).
            
          
          - `welcome_message_custom_text` (optional)
            Type: string
            
            This organization's configured custom message for Welcome Bot
            to send to new user accounts, in Zulip Markdown format.
            
            Maximum length is 8000 Unicode code points.
            
            **Changes**: New in Zulip 11.0 (feature level 416).
            
          
          - `workplace_users_group` (optional)
            Type: any & integer | object
            
            allOf:
              Type: any
              
              A [group-setting value](/api/group-setting-values) defining the set of
              users who will be considered as workplace users for billing.
              
              **Changes**: New in Zulip 12.0 (feature level 477).
              
            
              Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
          
          - `zulip_update_announcements_stream_id` (optional)
            Type: integer
            
            The ID of the channel to which automated messages announcing
            new features or other end-user updates about the Zulip software are sent.
            
            Will be `-1` if such automated messages are disabled.
            
            Since these automated messages are sent by the server, this field is
            primarily relevant to clients containing UI for changing it.
            
            **Changes**: New in Zulip 9.0 (feature level 242).
            
          
          Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent to all users in a Zulip organization when the
        [default settings for new users][new-user-defaults]
        of the organization (realm) have changed.
        
        [new-user-defaults]: /help/configure-default-new-user-settings
        
        See [PATCH /realm/user_settings_defaults](/api/update-realm-user-settings-defaults)
        for details on possible properties.
        
        **Changes**: New in Zulip 5.0 (feature level 95).
        
        
        Example:
        
        ```json
        {
          "type": "realm_user_settings_defaults",
          "op": "update",
          "property": "left_side_userlist",
          "value": false,
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["realm_user_settings_defaults"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `property` (optional)
          Type: string
          
          The name of the property that was changed.
          
        
        - `value` (optional)
          Type: boolean | integer | string
          
          The new value of the property.
          
          
          oneOf:
            Type: boolean
          
            Type: integer
          
            Type: string
        
        Additional properties: false
      
        Type: object
        
        Event containing details of newly created drafts.
        
        
        Example:
        
        ```json
        {
          "type": "drafts",
          "op": "add",
          "drafts": [
            {
              "id": 17,
              "type": "private",
              "to": [
                6
              ],
              "topic": "",
              "content": "Hello there!",
              "timestamp": 15954790200
            }
          ]
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["drafts"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `drafts` (optional)
          Type: Array<Draft>
          
          An array containing objects for the newly created drafts.
          
          
          Items:
            Reference: [Draft](/api/models/draft.md); Type: Draft
            
            A dictionary for representing a message draft.
            
        
        Additional properties: false
      
        Type: object
        
        Event containing details for an edited draft.
        
        
        Example:
        
        ```json
        {
          "type": "drafts",
          "op": "update",
          "draft": {
            "id": 17,
            "type": "private",
            "to": [
              6,
              7,
              8,
              9,
              10
            ],
            "topic": "",
            "content": "Hello everyone!",
            "timestamp": 15954790200
          }
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["drafts"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `draft` (optional)
          Reference: [Draft](/api/models/draft.md); Type: Draft
          
          A dictionary for representing a message draft.
          
        
        Additional properties: false
      
        Type: object
        
        Event containing the ID of a deleted draft.
        
        
        Example:
        
        ```json
        {
          "type": "drafts",
          "op": "remove",
          "draft_id": 17
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["drafts"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `draft_id` (optional)
          Type: integer
          
          The ID of the draft that was just deleted.
          
        
        Additional properties: false
      
        Type: object
        
        Event containing details of a newly configured navigation view.
        
        **Changes**: New in Zulip 11.0 (feature level 390).
        
        
        Example:
        
        ```json
        {
          "type": "navigation_view",
          "op": "add",
          "navigation_view": {
            "fragment": "narrow/is/alerted",
            "is_pinned": true,
            "name": "Alert Words"
          }
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["navigation_view"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `navigation_view` (optional)
          Reference: [NavigationView](/api/models/navigationview.md); Type: NavigationView
          
          Represents a user's personal configuration for a specific
          navigation view (displayed most visibly at the top of the web
          application's left sidebar).
          
          Navigation views can be either an override to the default
          behavior of a built-in view, or a custom view.
          
          **Changes**: New in Zulip 11.0 (feature level 390).
          
        
        Additional properties: false
      
        Type: object
        
        Event containing details of an update to an existing navigation view.
        
        **Changes**: New in Zulip 11.0 (feature level 390).
        
        
        Example:
        
        ```json
        {
          "type": "navigation_view",
          "op": "update",
          "fragment": "narrow/is/alerted",
          "data": {
            "is_pinned": false
          }
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["navigation_view"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `fragment` (optional)
          Type: string
          
          The unique URL hash of the navigation view being updated.
          
        
        - `data` (optional)
          Type: object
          
          A dictionary containing the updated properties of the navigation view.
          
          
          - `name` (optional)
            Type: string; nullable
            
            The user-facing name for custom navigation views. Omit this field for built-in views.
            
          
          - `is_pinned` (optional)
            Type: boolean; nullable
            
            Determines whether the view is pinned (true) or hidden in the menu (false).
            
          
          Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event containing the fragment of a deleted navigation view.
        
        **Changes**: New in Zulip 11.0 (feature level 390).
        
        
        Example:
        
        ```json
        {
          "type": "navigation_view",
          "op": "remove",
          "fragment": "narrow/is/mentioned"
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["navigation_view"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `fragment` (optional)
          Type: string
          
          The unique URL hash of the navigation view that was just deleted.
          
        
        Additional properties: false
      
        Type: object
        
        Event containing details of a newly created saved snippet.
        
        **Changes**: New in Zulip 10.0 (feature level 297).
        
        
        Example:
        
        ```json
        {
          "type": "saved_snippets",
          "op": "add",
          "saved_snippet": {
            "id": 1,
            "title": "Example",
            "content": "Welcome to the organization.",
            "date_created": 1681662420
          }
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["saved_snippets"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `saved_snippet` (optional)
          Reference: [SavedSnippet](/api/models/savedsnippet.md); Type: SavedSnippet
          
          Object containing the details of the saved snippet.
          
        
        Additional properties: false
      
        Type: object
        
        Event containing details of the edited saved snippet.
        
        Clients should update the existing saved snippet with the
        ID provided in the `saved_snippet` object.
        
        **Changes**: New in Zulip 10.0 (feature level 368).
        
        
        Example:
        
        ```json
        {
          "type": "saved_snippets",
          "op": "update",
          "saved_snippet": {
            "id": 1,
            "title": "Example",
            "content": "Welcome to the organization.",
            "date_created": 1681662420
          }
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["saved_snippets"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `saved_snippet` (optional)
          Reference: [SavedSnippet](/api/models/savedsnippet.md); Type: SavedSnippet
          
          Object containing the details of the saved snippet.
          
        
        Additional properties: false
      
        Type: object
        
        Event containing the ID of a deleted saved snippet.
        
        **Changes**: New in Zulip 10.0 (feature level 297).
        
        
        Example:
        
        ```json
        {
          "type": "saved_snippets",
          "op": "remove",
          "saved_snippet_id": 17
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["saved_snippets"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `saved_snippet_id` (optional)
          Type: integer
          
          The ID of the saved snippet that was just deleted.
          
          **Changes**: New in Zulip 10.0 (feature level 297).
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when a reminder is scheduled.
        
        **Changes**: New in Zulip 11.0 (feature level 399).
        
        
        Example:
        
        ```json
        {
          "type": "reminders",
          "op": "add",
          "reminders": [
            {
              "reminder_id": 17,
              "type": "private",
              "to": [
                6
              ],
              "content": "Hello there!",
              "rendered_content": "<p>Hello there!</p>",
              "scheduled_delivery_timestamp": 1681662420,
              "failed": false,
              "reminder_target_message_id": 42
            }
          ]
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["reminders"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `reminders` (optional)
          Type: Array<Reminder>
          
          An array of objects containing details of the newly created
          reminders.
          
          
          Items:
            Reference: [Reminder](/api/models/reminder.md); Type: Reminder
            
            Object containing details of the scheduled message.
            
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when a reminder
        is deleted.
        
        **Changes**: New in Zulip 11.0 (feature level 399).
        
        
        Example:
        
        ```json
        {
          "type": "reminders",
          "op": "remove",
          "reminder_id": 17
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["reminders"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `reminder_id` (optional)
          Type: integer
          
          The ID of the reminder that was deleted.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when scheduled messages
        are created.
        
        **Changes**: New in Zulip 7.0 (feature level 179).
        
        
        Example:
        
        ```json
        {
          "type": "scheduled_messages",
          "op": "add",
          "scheduled_messages": [
            {
              "scheduled_message_id": 17,
              "type": "private",
              "to": [
                6
              ],
              "content": "Hello there!",
              "rendered_content": "<p>Hello there!</p>",
              "scheduled_delivery_timestamp": 1681662420,
              "failed": false
            }
          ]
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["scheduled_messages"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `scheduled_messages` (optional)
          Type: Array<ScheduledMessage>
          
          An array of objects containing details of the newly created
          scheduled messages.
          
          
          Items:
            Reference: [ScheduledMessage](/api/models/scheduledmessage.md); Type: ScheduledMessageBase & any
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when a scheduled message
        is edited.
        
        **Changes**: New in Zulip 7.0 (feature level 179).
        
        
        Example:
        
        ```json
        {
          "type": "scheduled_messages",
          "op": "update",
          "scheduled_message": {
            "scheduled_message_id": 17,
            "type": "private",
            "to": [
              6
            ],
            "content": "Hello there!",
            "rendered_content": "<p>Hello there!</p>",
            "scheduled_delivery_timestamp": 1681662420,
            "failed": false
          }
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["scheduled_messages"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `scheduled_message` (optional)
          Reference: [ScheduledMessage](/api/models/scheduledmessage.md); Type: ScheduledMessageBase & any
        
        Additional properties: false
      
        Type: object
        
        Event sent to a user's clients when a scheduled message
        is deleted.
        
        **Changes**: New in Zulip 7.0 (feature level 179).
        
        
        Example:
        
        ```json
        {
          "type": "scheduled_messages",
          "op": "remove",
          "scheduled_message_id": 17
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["scheduled_messages"]
        
        - `op` (optional)
          Type: string
          
          enum: ["remove"]
        
        - `scheduled_message_id` (optional)
          Type: integer
          
          The ID of the scheduled message that was deleted.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to users in an organization when a channel folder is created.
        
        **Changes**: New in Zulip 11.0 (feature level 389).
        
        
        Example:
        
        ```json
        {
          "type": "channel_folder",
          "op": "add",
          "channel_folder": {
            "name": "fronted",
            "creator_id": 9,
            "date_created": 1717484476,
            "description": "Channels for frontend discussions",
            "rendered_description": "<p>Channels for frontend discussions</p>",
            "order": 1,
            "id": 2,
            "is_archived": false
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["channel_folder"]
        
        - `op` (optional)
          Type: string
          
          enum: ["add"]
        
        - `channel_folder` (optional)
          Reference: [ChannelFolder](/api/models/channelfolder.md); Type: ChannelFolder
          
          Object containing the channel folder's attributes.
          
        
        Additional properties: false
      
        Type: object
        
        Event sent to users in an organization when a channel folder is updated.
        
        **Changes**: New in Zulip 11.0 (feature level 389).
        
        
        Example:
        
        ```json
        {
          "type": "channel_folder",
          "op": "update",
          "data": {
            "name": "New frontend"
          },
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["channel_folder"]
        
        - `op` (optional)
          Type: string
          
          enum: ["update"]
        
        - `channel_folder_id` (optional)
          Type: number
          
          ID of the updated channel folder.
          
        
        - `data` (optional)
          Type: object
          
          Dictionary containing the changed details of the channel folder.
          
          
          - `name` (optional)
            Type: string
            
            The new name of the channel folder. Only present if the channel
            folder's name changed.
            
          
          - `description` (optional)
            Type: string
            
            The new description of the channel folder. Only present if the
            description changed.
            
            See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
            
          
          - `rendered_description` (optional)
            Type: string
            
            The new rendered description of the channel folder. Only present
            if the description changed.
            
          
          - `is_archived` (optional)
            Type: boolean
            
            Whether the channel folder is archived or not. Only present if
            the channel folder is archived or unarchived.
            
          
          Additional properties: false
        
        Additional properties: false
      
        Type: object
        
        Event sent to users in an organization when channel folders are reordered.
        
        **Changes**: New in Zulip 11.0 (feature level 418).
        
        
        Example:
        
        ```json
        {
          "type": "channel_folder",
          "op": "reorder",
          "order": [
            3,
            1,
            2
          ],
          "id": 0
        }
        ```
        
        - `id` (optional)
          Reference: [EventIdSchema](/api/models/eventidschema.md); Type: EventIdSchema
          
          The ID of the event. Events appear in increasing order but may not be consecutive.
          
        
        - `type` (optional)
          Type: EventTypeSchema & any
          
          allOf:
            Reference: [EventTypeSchema](/api/models/eventtypeschema.md); Type: EventTypeSchema
            
            The event's type, relevant both for client-side dispatch and server-side
            filtering by event type in [POST /register](/api/register-queue).
            
          
            Type: any
            
            enum: ["channel_folder"]
        
        - `op` (optional)
          Type: string
          
          enum: ["reorder"]
        
        - `order` (optional)
          Type: Array<integer>
          
          A list of channel folder IDs representing the new order.
          
          
          Items:
            Type: integer
        
        Additional properties: false
  
  - `queue_id` (optional)
    Type: string
    
    The ID of the registered queue.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [BadEventQueueIdError](/api/models/badeventqueueiderror.md); Type: JsonResponseBase & any & any

  Type: any
  
  #### BAD_EVENT_QUEUE_ID errors
  
  This error occurs if the target event queue has been garbage collected.
  A compliant client will handle this error by re-initializing itself
  (e.g. a Zulip web app browser window will reload in this case).
  
  See [the /register endpoint docs](/api/register-queue) for details on how to
  handle these correctly.
  
  The following is the error response in such case:
  

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/events?queue_id=fb67bf8a-c031-47cc-84cf-ed80accacda8&last_event_id=-1&dont_block=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/events?queue_id=fb67bf8a-c031-47cc-84cf-ed80accacda8&last_event_id=-1&dont_block=true', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/events?queue_id=fb67bf8a-c031-47cc-84cf-ed80accacda8&last_event_id=-1&dont_block=true')
print(response.text)
```
