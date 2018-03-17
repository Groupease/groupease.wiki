# Reject a Channel Invitation

Allows a recipient to reject a Channel Invitation. The invitation will be removed from the server and the recipient will not become a Channel Member.

**URL** : `/api/users/:userId/channel-invitations/:channelInvitationId/rejection`

**URL Parameters** :
`userId=[long]` where `userId` is the ID of a User on the server.
`channelInvitationId=[long]` where `channelInvitationId` is the ID of a Channel Invitation on the server.

**Method** : `POST`

**Auth required** : YES

**Permissions required** : User is Invitation Recipient.

**Data constraints** : `{}`

**Data example**: Request body is ignored.

## Success Responses

**Condition** : If the Channel Invitation exists and Authenticated User is Recipient.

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

**Condition** : If there was no Channel Invitation found to reject.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelInvitationNotFoundException",
    "message": "Channel Invitation {id} not found."
}
```

### Or

**Condition** : Authorized User is not the Recipient.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelInvitationRejectionByNonRecipientException",
    "message": "Channel Invitations can only be rejected by the recipient."
}
```
