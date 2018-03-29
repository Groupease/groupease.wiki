# Accept a Group Invitation Request

Allows a recipient to accept a Group Invitation,
immediately adding the recipient as a Group Member.

**URL** : `/api/users/:userId/channels/:channelID/group-invitations/:groupInvitationID/acceptance`

**URL Parameters** :
`userId=[long]` where `userId` is the ID of a User on the server.
`channelInvitationId=[long]` where `channelInvitationId` is the ID of a Channel Invitation on the server.
`groupInvitationId=[long]` where `groupInvitationId` is the ID of a Group Invitation on the server.

**Method** : `POST`

**Auth required** : YES

**Permissions required** : User is Invitation Recipient and member of channel.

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

### Or

**Condition** : If there was no Group Invitation found to accept.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupInvitationNotFoundException",
    "message": "Group Invitation {id} not found."
}
```

### Or

**Condition** : Authorized User is not the Recipient.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupInvitationAcceptanceByNonRecipientException",
    "message": "Group Invitations can only be accepted by the recipient."
}
```
