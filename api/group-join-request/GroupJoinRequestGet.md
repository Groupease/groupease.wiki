# Get Single Channel Join Request

Returns the details for a single Channel Join Request.

**URL** : `/api/channels/:channelId/groups/groupID/Groupjoin-requests/:GroupjoinRequestId`

**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.
`groupId=[long]` where `groupId` is the ID of a Group on the server.
`GroupjoinRequestId=[long]` where `GroupjoinRequstId` is the ID of a Group Join Request for the Geoup on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : User is member of group.

**Data constraints** : `{}`

## Success Responses

**Condition** : The Channel with the provided ID exists and the Join Request with the provided ID exists

**Code** : `200 OK`

**Content** :

```json
{
    "id": 12345,
    "requestor": {
        "id": 2,
        "name": "George P. Burdell",
        "email": "gpburdell@gatech.edu",
        "picture": "https://example.com/avatars/gatech/gpburdell.png",
        "nickname": "gpb01"
    },
    "comments": "Late registrant for this section - can I please be added to this Group?",
    "createdOn": 1520000000000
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

**Condition** : Authenticated User is not an Owner of the Channel.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelJoinRequestViewByNonOwnerException",
    "message": "Channel join requests can only be viewed by an owner of the channel."
}
```

### Or

**Condition** : If either the `channelId` parameter or `GroupjoinRequestId` or `groupID` parameter is not valid on the server.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupJoinRequestNotFoundException",
    "message": "The provided combination of channel ID and Group and request ID is not valid."
}
```
