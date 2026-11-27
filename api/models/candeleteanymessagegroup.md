# CanDeleteAnyMessageGroup

Type: integer | object & any

Schema: [CanDeleteAnyMessageGroup](/api/models/candeleteanymessagegroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to delete any message in the channel.
  
  Note that a user must [have content access](/help/channel-permissions) to a
  channel in order to delete any message in the channel.
  
  Users present in the organization-level `can_delete_any_message_group`
  setting can always delete any message in the channel if they
  [have content access](/help/channel-permissions) to that channel.
  
  **Changes**: New in Zulip 11.0 (feature level 407). Prior to this
  change, only the users in `can_delete_any_message_group` were able
  delete any message in the organization.
  
  [setting-values]: /api/group-setting-values
  