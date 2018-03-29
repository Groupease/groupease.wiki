# List All the Group Invitations for a User

Return all Group Invitations by sent date in descending order.

**URL** : `/api/users/:userId/channels/:channelID/group-invitations/`

**URL Parameters** : `userId=[long]` where `userId` is the ID of a User on the server.
                     `channelId=[long]` where `channelId` is the ID of a channel on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : Need to be member of the channel to access its groups' invitation.

**Data constraints** : `{}`

## Success Responses

**Condition** : There are no existing Group Invitations in the channel for the authenticated user who is the member of that channel.

**Code** : `200 OK`

**Content** : `[]`

### OR

**Condition** : There are existing Group Invitations for the authenticated user.

**Code** : `200 OK`

**Content** : In this example, there is one Group Invitations in channel
for the authenticated user:

```json
[
    {
        "id": 12345,
        "group": {
            "id": 2,
            "name": "CS6675-Team1",
            "description": "Groupease",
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
        },
       channel: 1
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

**Condition** : Authorized User is not User specified in URL.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupInvitationViewByNonRecipientException",
    "message": "Group Invitations can only be viewed by the recipient."
}
```

