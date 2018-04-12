# Delete an Existing Group Invitation

Allows a Group member to delete (i.e. withdraw) an existing Group Invitation.

**URL** : `/api/users/:userId/channels/:channelID/group-invitations/:groupInvitationID`

**URL Parameters** : `userId=[long]` where `userId` is the ID of a User on the server.
                     `channelId=[long]` where `channelId` is the ID of a channel on the server.
                     `groupInvitationId=[long]` where `groupInvitationId` is the ID of group inviation on the server.`

**Method** : `DELETE`

**Auth required** : YES

**Permissions required** : User is a Group member

**Data** : `{}`

## Success Responses

**Condition** : If the Group Invitation exists and Authenticated User is a Group member.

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

**Condition** : If there was no Group Invitation found to delete.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupInvitationNotFoundException",
    "message": "Group Invitation {id} not found."
}
```

### Or

**Condition** : Authorized User is not an member of Group in Invitation.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupInvitationDeleteByNonmemberException",
    "message": "Channel Invitation {id} can only be deleted by a channel member."
}
```
