# Create Channel

Create a new Channel if a Channel with the provided name does
not already exist.

**URL** : `/api/channels/`

**Method** : `POST`

**Auth required** : YES

**Permissions required** : None

**Data constraints**

Channel 'name' MUST be provided, unique, and not empty.
Channel 'description' MAY be provided.
Channel 'id' MUST NOT be provided.

```json
{
    "name": "[unicode 1 char min]"
}
```

**Data example** Name field must be sent.

```json
{
    "name": "CS6675-Spring-2018",
    "description": "Advanced Internet Applications - Spring 2018"
}
```

## Success Response

**Condition** : If everything is OK and a Channel did not exist with this name.

**Code** : `201 CREATED`

**Content example**

```json
{
    "id": 2,
    "name": "CS6675-Spring-2018",
    "description": "Advanced Internet Applications - Spring 2018",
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

**Condition** : If `name` field is absent.

**Code** : `400 BAD REQUEST`

**Content example**

```json
{
    "type": "io.github.groupease.exception.ChannelNameMissingException",
    "message": "Channel `name` is required."
}
```
