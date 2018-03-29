# Reject a Group Invitation Request

Allows a recipient to reject a Group Invitation. The invitation will be removed from the server and the recipient will not become a Group Member.


**URL** : `/api/users/:userId/channels/:channelID/group-invitations/:groupInvitationID/rejection`

**URL Parameters** : `userId=[long]` where `userId` is the ID of a User on the server.
                     `channelId=[long]` where `channelId` is the ID of a channel on the server.
                     `groupInvitationId=[long]` where `groupInvitationId` is the ID of group inviation on the server.`


**Method** : `POST`

**Auth required** : YES

**Permissions required** : User is Invitation Recipient, member of channel.

**Data constraints** : `{}`

**Data example**: Request body is ignored.

## Success Responses

**Condition** : If the Group Invitation exists and Authenticated User is Recipient and member of channel.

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

**Condition** : User is not member of the channel. If user received invitation before but now he is no longer the member of the channel, he should not have access to that invitation, if such invitations are not handled(deleted) by the system

**Code** : `401 Unauthorized`

**Content** :

```json
{
    "type": "io.github.groupease.exception.NotMemberException",
    "message": "User needs to be member of the channel."
}
```

### Or

**Condition** : If there was no Group Invitation found to reject.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupInvitationNotFoundException",
    "message": "Channel Invitation {id} not found."
}
```

### Or

**Condition** : Authorized User is not the Recipient.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupInvitationRejectionByNonRecipientException",
    "message": "Group Invitations can only be rejected by the recipient."
}
```
