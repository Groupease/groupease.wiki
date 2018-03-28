# Delete Channel

Delete the Channel with the provided `id` if the Authenticated User is an Owner of the Channel.

**URL** : `/api/channel/:id`

**URL Parameters** : `id=[long]` where `id` is the ID of the Channel in the database.

**Method** : `DELETE`

**Auth required** : YES

**Permissions required** : User is a Channel Owner

**Data** : `{}`

## Success Responses

**Condition** : If the Channel exists and User is a Channel Owner.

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

**Condition** : If there was no Channel found to delete.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNotFoundException",
    "message": "Channel {id} not found."
}
```

### Or

**Condition** : Authorized User is not an Owner of Channel at URL.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelDeleteByNonOwnerException",
    "message": "Channel {id} cannot be deleted by a non-owner."
}
```

## Notes

* Will remove memberships for this Channel for all Users that had access.
