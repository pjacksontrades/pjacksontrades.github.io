# BasicChannel

Type: BasicChannelBase & any

Schema: [BasicChannel](/api/models/basicchannel.md)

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
  
  - `can_subscribe_group` (required)
    Type: any
  
  - `can_resolve_topics_group` (optional)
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
    
    **Changes**: New in Zulip 8.0 (feature level 199). Previously, this
    statistic was available only in subscription objects.
    
  
  Additional properties: false