# Create a Group

Create a new Group if a Group with the provided name does
not already exist.

**URL** : `/api/channels/:channelID/groups/`

**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.
`groupId=[long]` where `groupId` is the ID of a Group on the server.


**Method** : `POST`

**Auth required** : YES

**Permissions required** : User needs to be member of the channel.

**Data constraints**

Group 'name' MUST be provided, unique, and not empty.
Group 'description' MAY be provided.
Group 'id' MUST NOT be provided.

```json
{
    "name": "[unicode 1 char min]"
}
```

**Data example** Name field must be sent.

```json
{
    "name": "CS6675-Team1",
    "description": "Groupease"
    "channel": 1
}
```

## Success Response

**Condition** : If everything is OK and a Group did not exist with this name.

**Code** : `201 CREATED`

**Content example**

```json
{
    "id": 2,
    "name": "CS6675-Team1",
    "description": "Groupease",
    "channel": 1,
    "lastUpdatedOn": 1519515667372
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

**Condition** : The Channel ID is not valid.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNotFoundException",
    "message": "Channel {id} not found."
}
```

**Condition** : User is not member of the channel.

**Code** : `401 Unauthorized`

**Content** :

```json
{
    "type": "io.github.groupease.exception.NotMemberException",
    "message": "User needs to be member of the channel."
}
```

### Or

**Condition** : If Group already exists with provided name.

**Code** : `409 CONFLICT`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupNameConflictException",
    "message": "Group with name '{name}' already exists."
}
```

### Or

**Condition** : If `name` field is absent.

**Code** : `400 BAD REQUEST`

**Content example**

```json
{
    "type": "io.github.groupease.exception.GroupNameMissingException",
    "message": "Group `name` is required."
}
```


