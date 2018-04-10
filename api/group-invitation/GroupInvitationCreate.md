# Create Group Invitation

Allows a Group member to create a new Group Invitation
so a User who is not a Group Member can join the Group.

**URL** : `/api/users/:userId/channels/:channelID/group-invitations`

**URL Parameters** : `userId=[long]` where `userId` is the ID of a User on the server.
`channelID=[long]` where `channelID` is the ID of a Channel on the server.


**Method** : `POST`

**Auth required** : YES

**Permissions required** : User is a Group member
                           

**Data constraints**

Group MUST be provided, and contain its 'id' field.
recipient MAY be provided. If it is provided, it MUST contain its 'id' field and the id must match the userId URL parameter.
 

```json
{
    "group": {
        "id": "[long]"
    },
    "recipient": {
        "id": "[long]"
    }
}
```


## Success Responses

**Condition** : If everything is OK.

**Code** : `201 CREATED`

**Content example**

```json
[
    {
        "id": 12345,
        "group": {
            "id": 2,
            "channel": 1,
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

**Condition** : If Group `id` field is absent.

**Code** : `400 BAD REQUEST`

**Content example**

```json
{
    "type": "io.github.groupease.exception.GroupIdMissingException",
    "message": "Group `id` is required."
}
```

### Or

**Condition** : If Recipient `id` field is absent.

**Code** : `400 BAD REQUEST`

**Content example**

```json
{
    "type": "io.github.groupease.exception.RecipientIdMissingException",
    "message": "Recipient `id` is required."
}
```

### Or

**Condition** : If Channel does not exist with the provided Channel `id` parameter.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNotFoundException",
    "message": "Channel {id} not found."
}
```

### Or

**Condition** : If Group does not exist with the provided Group `id` parameter.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupNotFoundException",
    "message": "Group {id} not found."
}
```

### Or

**Condition** : Authorized User is not a member of Group at URL.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.NotGroupMemberException",
    "message": "Cannot send an invitation for a Group you are not a member of"
}
```

### Or

**Condition** : If Recipient does not exist with the provided Recipient `id` parameter.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.RecipientNotFoundException",
    "message": "Recipient {id} not found."
}
```
