# List All Channel Join Requests for a Channel

Returns details for all outstanding Channel Join Requests for a channel.

**URL** : `/api/channels/:channelId/join-requests/`

**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : User is an Owner of the specified Channel.

**Data constraints** : `{}`

## Success Responses

**Condition** : The Channel with the provided ID exists.

**Code** : `200 OK`

**Content** :

```json
[
    {
        "id": 12345,
        "requestor": {
            "id": 2,
            "name": "George P. Burdell",
            "email": "gpburdell@gatech.edu",
            "picture": "https://example.com/avatars/gatech/gpburdell.png",
            "nickname": "gpb01"
        },
        "comments": "Late registrant for this section - can I please be added to this Groupease channel?",
        "createdOn": 1520000000000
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

**Condition** : Authenticated User is not an owner of the channel.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelJoinRequestViewByNonOwnerException",
    "message": "Channel join requests can only be viewed by an owner of the channel."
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
