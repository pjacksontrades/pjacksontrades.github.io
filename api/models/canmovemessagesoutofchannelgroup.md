# CanMoveMessagesOutOfChannelGroup

Type: integer | object & any

Schema: [CanMoveMessagesOutOfChannelGroup](/api/models/canmovemessagesoutofchannelgroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to move messages out of this channel.
  
  Note that a user must [have content access](/help/channel-permissions) to a
  channel in order to move messages out of the channel.
  
  Channel administrators and users present in the organization-level
  `can_move_messages_between_channels_group` setting can always move messages
  out of the channel if they [have content access](/help/channel-permissions) to
  the channel.
  
  **Changes**: New in Zulip 11.0 (feature level 396). Prior to this
  change, only the users in `can_move_messages_between_channels_group` were able
  move messages between channels.
  
  [setting-values]: /api/group-setting-values
  