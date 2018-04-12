# List All Group Join Requests for a Group or Recipient

Returns details for all outstanding Group Join Requests for a group.

**URL** : `/api/channels/:channelId/groups/:groupId/groupjoin-requests/`


**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.
`groupId=[long]` where `groupId` is the ID of a Group on the server.
**Method** : `GET`

**Auth required** : YES

**Permissions required** : User is the member of the group.

**Data constraints** : `{}`

## Success Responses

**Condition** : The Group with the provided ID exists.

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
        "comments": "Late registrant for this section - can I please be added to this group?",
        "status": "Pending group member review",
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

**Condition** : The Channel ID is not valid.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNotFoundException",
    "message": "Channel {id} not found."
}
```
### Or

**Condition** : The Group ID is not valid.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.GroupNotFoundException",
    "message": "Group {id} not found."
}
```