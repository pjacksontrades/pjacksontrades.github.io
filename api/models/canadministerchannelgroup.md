# CanAdministerChannelGroup

Type: integer | object & any

Schema: [CanAdministerChannelGroup](/api/models/canadministerchannelgroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to administer this channel.
  
  Organization administrators can administer every channel as though they were
  in this group without being explicitly listed here.
  
  Note that a user must have metadata access to a channel and permission
  to administer the channel in order to modify this setting.
  
  **Changes**: Prior to Zulip 10.0 (feature level 349) a user needed to
  [have content access](/help/channel-permissions) to a channel in
  order to modify it. The exception to this rule was that organization
  administrators can edit channel names and descriptions without
  having full access to the channel.
  
  New in Zulip 10.0 (feature level 325). Prior to this
  change, the permission to administer channels was limited to realm
  administrators.
  
  [setting-values]: /api/group-setting-values
  