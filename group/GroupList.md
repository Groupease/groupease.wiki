# List All Groups in a Channel

Return all Groups in alphabetical order by name.

**URL** : `/api/channels/:channelID/groups`

**URL Parameters** : `channelId=[long]` where `channelId` is the ID of a Channel on the server.
`groupId=[long]` where `groupId` is the ID of a Group on the server.

**Method** : `GET`

**Auth required** : YES

**Permissions required** : User needs to be the member of the group.

**Data constraints** : `{}`

## Success Responses

**Condition** : There are no existing Groups.

**Code** : `200 OK`

**Content** : `[]`

### OR

**Condition** : There are existing Groups.

**Code** : `200 OK`

**Content** : In this example, there are two Groups under channel 1
`CS6675-Team1` and `CS6675-Team2`:

```json
[
    {
        "id": 2,
        "name": "CS6675-Team1",
        "description": "Groupease",
        "channel":1,
        "lastUpdatedOn": 1519515667372
    },
    {
        "id": 1,
        "name": "CS6675-Team2",
        "description": "Geolocator",
        "channel":1,
        "lastUpdatedOn": 1501500000000
    }
]
```

## Error Response

**Condition** : User is not member of the channel.

**Code** : `401 Unauthorized`

**Content** :

```json
{
    "type": "io.github.groupease.exception.NotMemberException",
    "message": "User needs to be member of the channel."
}
```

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

