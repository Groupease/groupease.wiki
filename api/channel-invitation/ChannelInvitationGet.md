# Get Single Channel Invitation

Return a details for a single Channel Invitation.

**URL** : `/api/users/:userId/channel-invitations/:channelInvitationId`

**URL Parameters** :
`userId=[long]` where `userId` is the ID of a User on the server.
`channelInvitationId=[long]` where `channelInvitationId` is the ID of a Channel Invitation on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : User is Invitation Recipient.

**Data constraints** : `{}`

## Success Responses

**Condition** : The Channel with the provided ID exists.

**Code** : `200 OK`

**Content** :

```json
{
    "id": 12345,
    "channel": {
        "id": 2,
        "name": "CS6675-Spring-2018",
        "description": "Advanced Internet Applications - Spring 2018",
        "lastUpdatedOn": 1519515667372
    },
    "createdOn": 1520000000000,
    "recipient": {
        "id": 99,
        "email": "john.doe@example.org",
        "name": "John Doe",
        "picture": "https://upload.wikimedia.org/wikipedia/commons/f/fa/Wikipedia-iconsdaa.png",
        "nickname": "jdoe2",
        "lastUpdatedOn": 1501500000000
    },
    "sentBy": {
        "id": 88,
        "email": "jane.doe@example.org",
        "name": "Jane Doe",
        "picture": "https://upload.wikimedia.org/wikipedia/commons/f/fa/Wikipedia-iconsdaa.png",
        "nickname": "jdoe1",
        "lastUpdatedOn": 1502000000000
    }
}
```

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

**Condition** : Authorized User is not the Recipient.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelInvitationViewByNonRecipientException",
    "message": "Channel Invitations can only be viewed by the recipient."
}
```

### Or

**Condition** : If Channel Invitation does not exist with the provided `channelInvitationId` parameter.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelInvitationNotFoundException",
    "message": "Channel Invitation {id} not found."
}
```
