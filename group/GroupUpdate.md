# Update Group

Update an existing Group if and only if they are an Owner of the Group.

**URL** : `/api/channel/:channelId/groups/:groupid`

**URL Parameters** : `channelId=[long]` where `channelId` is the ID of the Channel on the server.
                     `groupId=[long]` where `groupId` is the ID of the Group on the server.

**Method** : `PUT`

**Auth required** : YES

**Permissions required** : `User is member of channel`
                           `User is a Group Owner`

**Data constraints** :
Channel 'id' MUST be provided.
Group 'id' MUST be provided.
Group 'name' MUST be provided, unique, and not empty.
Group 'description' MAY be provided.

```json
{
    "id": "[long]",
    "name": "[unicode 1 char min]",
    "channel":"[long]"
}
```

**Data example** ID must match ID in URL. Additional fields are allowed, but are ignored.

```json
{
    "id": 2,
    "name": "CS6675-Team1",
     "channel": 1,
    "description": "Groupease"
}
```

## Success Responses

**Condition** : Update can be performed by an Owner of the Group.

**Code** : `200 OK`

**Content example** : For the example above, when the 'name' and 'description' are updated and
posted to `/api/channels/1/groups/2`...

```json
{
    "id": 2,
    "name": "CS6675-Team1",
    "description": "Groupease",
    "channel":1,
    "lastUpdatedOn": 1519515667372
}
```

## Error Response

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

**Condition** : Group does not exist at URL

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupNotFoundException",
    "message": "Group {id} not found."
}
```

### Or

**Condition** : Authorized User is not Owner of Group at URL.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupEditByNonOwnerException",
    "message": "Group {id} cannot be edited by a non-owner."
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

**Condition** : ID of Group data does not match ID in URL.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupIdMismatchException",
    "message": "Group {id} does not match URL {id}."
}
```

### Or

**Condition** : Group provided is missing the required 'id' field.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupIdMissingException",
    "message": "Group {id} does not match URL {id}."
}
```

### Or

**Condition** : Group provided has `id` field, but is missing the required 'name' field.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupNameMissingException",
    "message": "Group {id} does not match URL {id}."
}
```

## Notes

### Data ignored

Endpoint will ignore irrelevant and read-only data such as parameters that
don't exist, or the `lastUpdatedOn` field which is not user-editable.

E.g. if Group already exits:

**Data example**

```json
{
    "id": 2,
    "name": "CS6675-Team1",
    "description": "Groupease",
    "channel":1,
    "lastUpdatedOn": 100,
    "extraProperty": "This will be ignored and dropped."
}
```

**Code** : `200 OK`

**Content example**

```json
{
    "id": 2,
    "name": "CS6675-Team1",
    "channel":1,
    "description": "Groupease",
    "lastUpdatedOn": 1519515667372
}
```

