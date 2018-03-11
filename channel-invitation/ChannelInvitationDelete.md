# Delete an Existing Channel Invitation

Allows a Channel Owner to delete (i.e. withdraw) an existing Channel Invitation.

**URL** : `/api/users/:userId/channel-invitations/:channelInvitationId`

**URL Parameters** :
`userId=[long]` where `userId` is the ID of the recipient User on the server.
`channelInvitationId=[long]` where `channelInvitationId` is the ID of a Channel Invitation on the server.

**Method** : `DELETE`

**Auth required** : YES

**Permissions required** : User is a Channel Owner

**Data** : `{}`

## Success Responses

**Condition** : If the Channel Invitation exists and Authenticated User is a Channel Owner.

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

**Condition** : If there was no Channel Invitation found to delete.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelInvitationNotFoundException",
    "message": "Channel Invitation {id} not found."
}
```

### Or

**Condition** : Authorized User is not an Owner of Channel in Invitation.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelInvitationDeleteByNonOwnerException",
    "message": "Channel Invitation {id} can only be deleted by a channel owner."
}
```
