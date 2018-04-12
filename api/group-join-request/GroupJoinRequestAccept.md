# Accept a Group Join Request

Allows an Group Member  to accept a Group Join Request, immediately adding the requestor as a Group Member.

**URL** : `/api/channels/:channelId/groups/groupID/groupjoin-requests/:groupjoinRequestId/acceptance`

**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.
`groupID=[long]` where `groupId` is the ID of the group on the server.
`groupjoinRequestId=[long]` where `groupjoinRequestId` is the ID of a Join Request for the specified group on the server.

**Method** : `POST`

**Auth required** : YES

**Permissions required** : User is an member  of the group.

**Data constraints** : `{}`

**Data example**: Request body is ignored.

## Success Responses

**Condition** : If the Join Request exists and the authenticated User is a member of the group.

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

**Condition** : If either the `channelId`or `groupID` or parameter or `joinRequestId` parameter is not valid on the server.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupJoinRequestNotFoundException",
    "message": "The provided combination of group ID and grouprequest ID is not valid."
}
```

### Or

**Condition** : Authenticated User is not a member of the group.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupJoinRequestViewByNonMemberException",
    "message": "Group join requests can only be accepted by a member of the group."
}
```
