# List All Channel Join Requests for a Channel

Returns details for all outstanding Channel Join Requests for a channel.

**URL** : `/api/channels/:channelId/join-requests/`

**URL Parameters** :
`channelId=[long]` where `channelId` is the ID of a Channel on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : User is an Owner of the specified Channel. Or, if the User is not a Member of the Channel, returns only Join Requests created by this User.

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
        "status": "Pending owner review",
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
