# Delete a Channel Member

Allows a User to remove a user (i.e. exit) an existing Channel.

**URL** : `/api/channels/:channelId/members/:memberId`

**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.
`memberId=[long]` where `memberId` is the ID of a member in this Channel on the server.

**Method** : `DELETE`

**Auth required** : YES

**Permissions required** : User is the owner of the channel, or the user themselves.

**Data** : `{}`

## Success Responses

**Condition** : If the member exists in channel and Authenticated User is the channel owner or user being removed.

**Code** : `204 NO CONTENT`

**Content** : `{}`

## Error Responses

**Condition** : User is not authenticated.

**Code** : `401 Unauthorized`

**Content** :

```json
{
    "type": "io.github.groupease.exception.NotSignedInException",
    "message": "Authentication is required."
}
```

### Or

**Condition** : If either the `channelId` parameter or `memberId` parameter is not valid on the server.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelJoinRequestNotFoundException",
    "message": "The provided combination of channel ID and member ID is not valid."
}
```

### Or

**Condition** : Authenticated User is not the requestor or channel owner.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelJoinRequestViewByNonOwnerException",
    "message": "Members can only be deleted by themselves or the channel owner."
}
```
