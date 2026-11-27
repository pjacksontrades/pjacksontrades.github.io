# CanDeleteOwnMessageGroup

Type: integer | object & any

Schema: [CanDeleteOwnMessageGroup](/api/models/candeleteownmessagegroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to delete the messages that they have sent in the channel.
  
  [update-group-setting]: /api/group-setting-values#updating-group-setting-values
  
  Note that a user must [have content access](/help/channel-permissions) to a
  channel in order to delete their own message in the channel.
  
  Users with permission to delete any message in the channel
  and users present in the organization-level `can_delete_own_message_group` setting
  can always delete their own messages in the channel if they
  [have content access](/help/channel-permissions) to that channel.
  
  **Changes**: New in Zulip 11.0 (feature level 407). Prior to this
  change, only the users in the organization-level `can_delete_any_message_group`
  and `can_delete_own_message_group` settings were able delete their own messages in
  the organization.
  
  [setting-values]: /api/group-setting-values
  