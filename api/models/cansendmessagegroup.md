# CanSendMessageGroup

Type: integer | object & any

Schema: [CanSendMessageGroup](/api/models/cansendmessagegroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to post in this channel.
  
  Note that a user must have metadata access to a channel and permission
  to administer the channel in order to modify this setting.
  
  Note that using this permission to send a message to a new topic requires
  also having permission to create new topics in the channel.
  
  **Changes**: New in Zulip 10.0 (feature level 333). Previously
  `stream_post_policy` field used to control the permission to
  post in the channel.
  
  [setting-values]: /api/group-setting-values
  