# Delete an Existing Channel Join Request

Allows a User to delete (i.e. withdraw) an existing Channel Join Request.

**URL** : `/api/channels/:channelId/join-requests/:joinRequestId`

**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.
`joinRequestId=[long]` where `joinRequestId` is the ID of a Join Request for this Channel on the server.

**Method** : `DELETE`

**Auth required** : YES

**Permissions required** : User is the one who created the Request

**Data** : `{}`

## Success Responses

**Condition** : If the Join Request exists and Authenticated User is the requestor.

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

**Condition** : Authenticated User is not the requestor.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelJoinRequestViewByNonOwnerException",
    "message": "Channel join requests can only be deleted by the requestor. Owners must Accept or Reject"
}
```
