# CanSubscribeGroup

Type: integer | object & any

Schema: [CanSubscribeGroup](/api/models/cansubscribegroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to subscribe themselves to this channel.
  
  Everyone, excluding guests, can subscribe to any public channel
  irrespective of this setting.
  
  Users in this group can subscribe to a private channel as well.
  
  Note that a user must [have content access](/help/channel-permissions)
  to a channel and permission to administer the channel in order to
  modify this setting.
  
  **Changes**: New in Zulip 10.0 (feature level 357).
  
  [setting-values]: /api/group-setting-values
  