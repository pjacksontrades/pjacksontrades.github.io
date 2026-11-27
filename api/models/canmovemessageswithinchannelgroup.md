# CanMoveMessagesWithinChannelGroup

Type: integer | object & any

Schema: [CanMoveMessagesWithinChannelGroup](/api/models/canmovemessageswithinchannelgroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to move messages within this channel.
  
  Note that a user must [have content access](/help/channel-permissions) to a
  channel in order to move messages within the channel.
  
  Channel administrators and users present in the organization-level
  `can_move_messages_between_topics_group` setting can always move messages
  within the channel if they [have content access](/help/channel-permissions) to
  the channel.
  
  **Changes**: New in Zulip 11.0 (feature level 396). Prior to this
  change, only the users in `can_move_messages_between_topics_group` were able
  move messages between topics of a channel.
  
  [setting-values]: /api/group-setting-values
  