# Delete an Existing Group Join Request

Allows a User to delete (i.e. withdraw) an existing Group Join Request.

**URL** : `/api/channels/:channelId/groups/groupID/groupjoin-requests/:groupjoinRequestId`

**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.
`groupId=[long]` where `groupId` is the ID of a Group on the server
`groupjoinRequestId=[long]` where `joinRequestId` is the ID of a Join Request for this Group on the server.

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

**Condition** : If either the `channelId` parameter or `groupID`or `joinRequestId` parameter is not valid on the server.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupJoinRequestNotFoundException",
    "message": "The provided combination of channel ID or groupID and request ID is not valid."
}
```

### Or

**Condition** : Authenticated User is not the requestor.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupJoinRequestViewByNonOwnerException",
    "message": "Group join requests can only be deleted by the requestor. Owners must Accept or Reject"
}
```
