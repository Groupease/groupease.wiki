# Create Channel Join Request

Allows a User who is not a Channel Member to send a Join Request to the Channel Owner(s).

**URL** : `/api/channels/:channelId/join-requests`

**URL Parameters** : `channelId=[long]` where `channelId` is the ID of a Channel on the server.

**Method** : `POST`

**Auth required** : YES

**Permissions required** : User is not already a member of the Channel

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
    "comments": "I was a late registrant to this section - can I please be added to this channel?"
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
    "comments": "Late registrant for this section - can I please be added to this Groupease channel?"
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

**Condition** : If Channel does not exist with the provided Channel `id` parameter.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNotFoundException",
    "message": "Channel {id} not found."
}
```

### Or

**Condition** : Authenticated User is already a member of Channel at URL.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelJoinRequestFromMemberException",
    "message": "You cannot request to join channel {id} because you are already a member."
}
```
