# CanRemoveSubscribersGroup

Type: integer | object & any

Schema: [CanRemoveSubscribersGroup](/api/models/canremovesubscribersgroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to remove subscribers from this channel.
  
  Organization administrators can unsubscribe others from a channel as though
  they were in this group without being explicitly listed here.
  
  Note that a user must have metadata access to a channel and permission
  to administer the channel in order to modify this setting.
  
  **Changes**: Prior to Zulip 10.0 (feature level 349), channel administrators
  could not unsubscribe other users if they were not an organization
  administrator or part of `can_remove_subscribers_group`. Realm administrators
  were not allowed to unsubscribe other users from a private channel if they
  were not subscribed to that channel.
  
  Prior to Zulip 10.0 (feature level 320), this value was always the integer
  ID of a system group.
  
  Before Zulip 8.0 (feature level 197), the `can_remove_subscribers_group`
  setting was named `can_remove_subscribers_group_id`.
  
  New in Zulip 6.0 (feature level 142).
  
  [setting-values]: /api/group-setting-values
  