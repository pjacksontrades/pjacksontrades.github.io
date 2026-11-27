# CanCreateTopicGroup

Type: integer | object & any

Schema: [CanCreateTopicGroup](/api/models/cancreatetopicgroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to create a new topic in this channel.
  
  Note that using this permission requires also having permission to
  send messages in the channel.
  
  Note that this must be the `role:everyone` [system group][system-groups]
  for [private channels with protected history][private-channels].
  
  **Changes**: New in Zulip 12.0 (feature level 441). Previously,
  if you could send messages in a channel, you could create topics in
  the channel.
  
  [setting-values]: /api/group-setting-values
  [private-channels]: /help/channel-permissions/#private-channels
  [system-groups]: /api/group-setting-values#system-groups
  