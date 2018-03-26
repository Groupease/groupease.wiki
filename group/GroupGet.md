# Get a Single Group


Return a details for a single Groupin the channel.

**URL** : `/api/channel/:channelID/groups/:groupid`

**URL Parameters** : `channelId=[long]` where `channelId` is the ID of the Channel on the server`
                       `groupId=[long]` where `groupId` is the ID of the Group on the server`.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : User need to be member of the channel.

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
    "channel":1,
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



**Condition** : If Group does not exist with the provided `id` parameter.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupNotFoundException",
    "message": "Channel {id} not found."
}
```

### Or

**Condition** : The Channel ID is not valid.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNotFoundException",
    "message": "Channel {id} not found."
}
```


**Condition** : User is not authenticated.

**Code** : `401 Unauthorized`

**Content** :

```json
{
    "type": "io.github.groupease.exception.NotSignedInException",
    "message": "Authentication is required."
}
```