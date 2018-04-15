# Get a Single Channel Member

Returns the details for a single Member in a Channel.

**URL** : `/api/channels/:channelId/members/:memberId`

**URL Parameters** :
* `channelId=[long]` where `channelId` is the ID of a Channel on the server.
* `memberId=[long]` where `memberId` is the ID of a Member in a Channel on the server.

**Method** : `GET`

### OR

**URL** : `/api/channels/:channelId/members?userId=:userId`

**URL Parameters** :
* `channelId=[long]` where `channelId` is the ID of a Channel on the server.
* `userId=[long]` where `userId` is the ID of a User that is a member in a Channel on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : User is a member of the Channel.

**Data constraints** : `{}`

## Success Responses

**Condition** : The Channel with the provided ID exists and the Member with the provided ID exists

**Code** : `200 OK`

**Content** :

```json
    {
        "id": 2,
        "name": "George P. Burdell",
        "email": "gpburdell@gatech.edu",
        "picture": "https://example.com/avatars/gatech/gpburdell.png",
        "nickname": "gpb01",
        "role": "owner",
        "joinedOn": 1520000000000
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

**Condition** : Authenticated User is not a member of the Channel.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelJoinRequestViewByNonOwnerException",
    "message": "Channel join requests can only be viewed by a member of the channel."
}
```

### Or

**Condition** : If either the `channelId` parameter or `memberId` parameter is not valid on the server.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelJoinRequestNotFoundException",
    "message": "The provided combination of channel ID and member ID is not valid."
}
```
