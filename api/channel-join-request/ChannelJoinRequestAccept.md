# Accept a Channel Join Request

Allows an Owner to accept a Channel Join Request, immediately adding the requestor as a Channel Member.

**URL** : `/api/channels/:channelId/join-requests/:joinRequestId/acceptance`

**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.
`joinRequestId=[long]` where `joinRequestId` is the ID of a Join Request for the specified Channel on the server.

**Method** : `POST`

**Auth required** : YES

**Permissions required** : User is an Owner of the Channel.

**Data constraints** : `{}`

**Data example**: Request body is ignored.

## Success Responses

**Condition** : If the Join Request exists and the authenticated User is an Owner of the Channel.

**Code** : `204 NO CONTENT`

**Content** : `{}`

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

**Condition** : If either the `channelId` parameter or `joinRequestId` parameter is not valid on the server.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelJoinRequestNotFoundException",
    "message": "The provided combination of channel ID and request ID is not valid."
}
```

### Or

**Condition** : Authenticated User is not an Owner of the Channel.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelJoinRequestViewByNonOwnerException",
    "message": "Channel join requests can only be accepted by an owner of the channel."
}
```
