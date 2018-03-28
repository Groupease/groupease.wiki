# Update Channel

Update an existing Channel if and only if they are an Owner of the Channel.

**URL** : `/api/channels/:id`

**URL Parameters** : `id=[long]` where `id` is the ID of the Channel on the server.

**Method** : `PUT`

**Auth required** : YES

**Permissions required** : User is a Channel Owner

**Data constraints** :

Channel 'id' MUST be provided.
Channel 'name' MUST be provided, unique, and not empty.
Channel 'description' MAY be provided.

```json
{
    "id": "[long]",
    "name": "[unicode 1 char min]"
}
```

**Data example** ID must match ID in URL. Additional fields are allowed, but are ignored.

```json
{
    "id": 2,
    "name": "CS6675-Spring-2018",
    "description": "Advanced Internet Applications - Spring 2018"
}
```

## Success Responses

**Condition** : Update can be performed by an Owner of the Channel.

**Code** : `200 OK`

**Content example** : For the example above, when the 'name' and 'description' are updated and
posted to `/api/channels/2`...

```json
{
    "id": 2,
    "name": "CS6675-Spring-2018",
    "description": "Advanced Internet Applications - Spring 2018",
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

### Or

**Condition** : Channel does not exist at URL

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNotFoundException",
    "message": "Channel {id} not found."
}
```

### Or

**Condition** : Authorized User is not Owner of Channel at URL.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelEditByNonOwnerException",
    "message": "Channel {id} cannot be edited by a non-owner."
}
```

### Or

**Condition** : If Channel already exists with provided name.

**Code** : `409 CONFLICT`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNameConflictException",
    "message": "Channel with name '{name}' already exists."
}
```

### Or

**Condition** : ID of Channel data does not match ID in URL.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelIdMismatchException",
    "message": "Channel {id} does not match URL {id}."
}
```

### Or

**Condition** : Channel provided is missing the required 'id' field.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelIdMissingException",
    "message": "Channel {id} does not match URL {id}."
}
```

### Or

**Condition** : Channel provided has `id` field, but is missing the required 'name' field.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNameMissingException",
    "message": "Channel {id} does not match URL {id}."
}
```

## Notes

### Data ignored

Endpoint will ignore irrelevant and read-only data such as parameters that
don't exist, or the `lastUpdatedOn` field which is not user-editable.

E.g. if Channel already exits:

**Data example**

```json
{
    "id": 2,
    "name": "CS6675-Spring-2018",
    "description": "Advanced Internet Applications - Spring 2018",
    "lastUpdatedOn": 100,
    "extraProperty": "This will be ignored and dropped."
}
```

**Code** : `200 OK`

**Content example**

```json
{
    "id": 2,
    "name": "CS6675-Spring-2018",
    "description": "Advanced Internet Applications - Spring 2018",
    "lastUpdatedOn": 1519515667372
}
```
