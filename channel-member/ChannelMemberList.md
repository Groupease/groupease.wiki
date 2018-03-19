# List All Members in a Channel

Returns members for a specified channel.

**URL** : `/api/channels/:channelId/members/`

**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : User is a member of the specified Channel.

**Data constraints** : `{}`

## Success Responses

**Condition** : The Channel with the provided ID exists.

**Code** : `200 OK`

**Content** :

```json
[
    {
        "id": 2,
        "name": "George P. Burdell",
        "email": "gpburdell@gatech.edu",
        "picture": "https://example.com/avatars/gatech/gpburdell.png",
        "nickname": "gpb01",
        "role": "owner",
        "joinedOn": 1520000000000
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

**Condition** : The Channel ID is not valid.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNotFoundException",
    "message": "Channel {id} not found."
}
```
