# List All Channel Invitations for a User

Return all Channel Invitations by sent date in descending order.

**URL** : `/api/users/:userId/channel-invitations/`

**URL Parameters** : `userId=[long]` where `userId` is the ID of a User on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

**Data constraints** : `{}`

## Success Responses

**Condition** : There are no existing Channel Invitations for the authenticated user.

**Code** : `200 OK`

**Content** : `[]`

### OR

**Condition** : There are existing Channel Invitations for the authenticated user.

**Code** : `200 OK`

**Content** : In this example, there is one Channel Invitations in system
for the authenticated user:

```json
[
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
]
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

**Condition** : Authorized User is not User specified in URL.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelInvitationViewByNonRecipientException",
    "message": "Channel Invitations can only be viewed by the recipient."
}
```
