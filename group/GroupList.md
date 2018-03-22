# List All Groups in a Channel

Return all Groups in alphabetical order by name.

**URL** : `/api/groups`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

**Data constraints** : `{}`

## Success Responses

**Condition** : There are no existing Groups.

**Code** : `200 OK`

**Content** : `[]`

### OR

**Condition** : There are existing Groups.

**Code** : `200 OK`

**Content** : In this example, there are two Channels in system
`CS6675-Team1` and `CS6675-Team2`:

```json
[
    {
        "id": 2,
        "name": "CS6675-Team1",
        "description": "Groupease",
        "lastUpdatedOn": 1519515667372
    },
    {
        "id": 1,
        "name": "CS6675-Team2",
        "description": "Geolocator",
        "lastUpdatedOn": 1501500000000
    }
]
```

## Error Response

**Condition** : User is not member of channel.

**Code** : `401 Unauthorized`

**Content** :

```json
{
    "type": "io.github.groupease.exception.NotMemberException",
    "message": "Only members of channel can view all the groups."
}
```
