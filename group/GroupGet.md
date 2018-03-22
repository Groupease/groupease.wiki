# Get a Single Group


Return a details for a single Group.

**URL** : `/api/groups/:id`

**URL Parameters** : `id=[long]` where `id` is the ID of the Group on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

**Data constraints** : `{}`

## Success Responses

**Condition** : The Group with the provided ID exists.

**Code** : `200 OK`

**Content** :

```json
{
    "id": 2,
    "name": "CS6675-Team1",
    "description": "Groupease",
    "lastUpdatedOn": 1519515667372
}
```

## Error Responses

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

**Condition** : If Group does not exist with the provided `id` parameter.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupNotFoundException",
    "message": "Channel {id} not found."
}
```
