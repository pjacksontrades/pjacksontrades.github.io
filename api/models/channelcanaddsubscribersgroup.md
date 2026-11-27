# ChannelCanAddSubscribersGroup

Type: integer | object & any

Schema: [ChannelCanAddSubscribersGroup](/api/models/channelcanaddsubscribersgroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to add subscribers to this channel.
  
  Users who can administer the channel or have similar realm-level
  permissions can add subscribers to a public channel regardless
  of the value of this setting.
  
  Users in this group need not be subscribed to a private channel to
  add subscribers to it.
  
  Note that a user must [have content access](/help/channel-permissions)
  to a channel and permission to administer the channel in order to
  modify this setting.
  
  **Changes**: New in Zulip 10.0 (feature level 342). Previously, there was no
  channel-level setting for this permission.
  
  [setting-values]: /api/group-setting-values
  