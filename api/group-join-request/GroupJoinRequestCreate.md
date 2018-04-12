# Create Group Join Request

Allows a User who is not a Group Member to send a Join Request to the Group Members(s).

**URL** : `/api/channels/:channelId/groups/groupID/groupjoin-requests`

**URL Parameters** : `channelId=[long]` where `channelId` is the ID of a Channel on the server.
`groupID=[long]` where `groupID` is the ID of the group.

**Method** : `POST`

**Auth required** : YES

**Permissions required** : User is not already a member of the Group
User is member of Channel

**Data constraints**

comments SHOULD be provided to provide context for this request to the Owner(s)

```json
{
    "comments": "free text describing request"
}
```

**Data example** 

```json
{
    "comments": "I was a late registrant to this section - can I please be added to this group?"
}
```

## Success Responses

**Condition** : If everything is OK.

**Code** : `201 CREATED`

**Content example**

```json
{
    "id": 12345,
    "createdOn": 1520000000000,
    "requestor": {
        "id": 2,
        "name": "George P. Burdell",
        "email": "gpburdell@gatech.edu",
        "picture": "https://example.com/avatars/gatech/gpburdell.png",
        "nickname": "gpb01"
    },
    "comments": "Late registrant for this section - can I please be added to this Group?"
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

**Condition** : If Group does not exist with the provided Channel `id`  and Group `id` parameter.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupNotFoundException",
    "message": "Group {id} not found."
}
```

### Or

**Condition** : Authenticated User is already a member of Group at URL.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupJoinRequestFromMemberException",
    "message": "You cannot request to join group {id} because you are already a member."
}
```







