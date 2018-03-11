# List All Channels

Return all Channels in alphabetical order by name.

**URL** : `/api/channels`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

**Data constraints** : `{}`

## Success Responses

**Condition** : There are no existing Channels.

**Code** : `200 OK`

**Content** : `[]`

### OR

**Condition** : There are existing Channels.

**Code** : `200 OK`

**Content** : In this example, there are two Channels in system
`CS6675-Spring-2018` and `CS8803-BDS-Fall-2017`:

```json
[
    {
        "id": 2,
        "name": "CS6675-Spring-2018",
        "description": "Advanced Internet Applications - Spring 2018",
        "lastUpdatedOn": 1519515667372
    },
    {
        "id": 1,
        "name": "CS8803-BDS-Fall-2017",
        "description": "Big Data Systems and Analytics - Fall 2017",
        "lastUpdatedOn": 1501500000000
    }
]
```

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
