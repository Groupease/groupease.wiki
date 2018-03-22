# Get Single Channel

Return a details for a single Channel.

**URL** : `/api/channels/:id`

**URL Parameters** : `id=[long]` where `id` is the ID of the Channel on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

**Data constraints** : `{}`

## Success Responses

**Condition** : The Channel with the provided ID exists.

**Code** : `200 OK`

**Content** :

```json
{
    "id": 2,
    "name": "CS6675-Spring-2018",
    "description": "Advanced Internet Applications - Spring 2018",
    "lastUpdatedOn": 1519515667372
}
```

## Error Responses

**Condition** : User is not member of channel.

**Code** : `401 Unauthorized`

**Content** :

```json
{
    "type": "io.github.groupease.exception.NotMemberException",
    "message": "User needs to be the member of the channel."
}
```

### Or

**Condition** : If Channel does not exist with the provided `id` parameter.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNotFoundException",
    "message": "Channel {id} not found."
}
```
