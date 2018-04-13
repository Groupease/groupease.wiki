# Update a Channel Member

Update an existing Channel Member profile if and only if they are the Channel Member.

**URL** : `/api/channels/:channelId/members/:memberId`

**URL Parameters** : `cid=[long]` where `cid` is the ID of the Channel on the server and `mid=[long]` where `mid` is the ID of the member in the channel.

**Method** : `PUT`

**Auth required** : YES

**Permissions required** : User is the member Channel Owner

**Data constraints** :

Channel 'cid' MUST be provided.
Member 'mid' MUST be provided, unique, and not empty.
Channel member 'interests' MAY be provided.

```json
{
    "cid": "[long]",
    "mid": "[long]",
    "interests": "{[unicode 1 char min]}"
}
```

**Data example** ID must match ID in URL. Additional fields are allowed, but are ignored.

```json
{
    "cid": 2,
    "mid": 14,
    "interests": {"java", "sql"}
}
```

## Success Responses

**Condition** : Update can be performed only by the member themselves.

**Code** : `200 OK`

## Error Response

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

**Condition** : Channel does not exist at URL

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNotFoundException",
    "message": "Channel {cid} not found."
}
```

### Or

**Condition** : Authorized User is not Channel Member at URL.

**Code** : `403 FORBIDDEN`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelMemberEditByNonOwnerException",
    "message": "Channel Member {mid} can only be edited by the channel member."
}
```

### Or

**Condition** : ID of Channel data does not match ID in URL.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelIdMismatchException",
    "message": "Channel {cid} does not match URL {cid}."
}
```

### Or

**Condition** : Channel provided is missing the required 'id' field.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelIdMissingException",
    "message": "Channel {cid} does not match URL {cid}."
}
```

### Or

**Condition** : Channel provided has `cid` field, but is missing the required 'mid' field.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "type": "io.github.groupease.exception.ChannelNameMissingException",
    "message": "Channel {mid} does not match URL {mid}."
}
```