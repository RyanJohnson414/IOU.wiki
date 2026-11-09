# Database Schema

```mermaid
flowchart LR
    U[(users documents)] -->|friends references| U
    U -->|slips references| I[(IOUs documents)]
    I -->|owner and recipient references| U
```

The diagram shows intended reference targets inferred from field names. The extracted schema identifies these fields as document references without enforcing the target collection.

| Collection | Type | Fields |
| --- | --- | --- |
| users | String | email, username, uid, phone_number, full_name, NPScomment |
| users | Integer| NPSscore|
| users | ImagePath | photo_url |
| users | DateTime | created_time |
| users | Boolean | notifications |
| users | List of document references | friends, slips |
| users | List of strings | friendRequests |
| IOUs | String | type, value |
| IOUs | DateTime | date_created, dueDate |
| IOUs | Boolean | isOpen |
| IOUs | Document reference | owner, recipient |

Dashboard reads IOUs. Friends, FriendRow2, friendRequests and RequestCard use users. Keep value as a string when handling existing records. Preserve the distinction between friendRequests strings and friends references.

## JSON Schema

This schema represents decoded documents using ISO date-time strings and reference paths. The snapshot does not establish required fields. The course-specific schema template was unavailable.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$defs": {
    "timestamp": {"type":"string","format":"date-time"},
    "ref": {"type":"string","pattern":"^[^/]+/[^/]+$"},
    "user": {
      "type":"object",
      "properties": {
        "email":{"type":"string"},"username":{"type":"string"},
        "photo_url":{"type":"string"},"uid":{"type":"string"},
        "created_time":{"$ref":"#/$defs/timestamp"},
        "phone_number":{"type":"string"},"full_name":{"type":"string"},
        "notifications":{"type":"boolean"},
        "friends":{"type":"array","items":{"$ref":"#/$defs/ref"}},
        "slips":{"type":"array","items":{"$ref":"#/$defs/ref"}},
        "friendRequests":{"type":"array","items":{"type":"string"}}
      }
    },
    "iou": {
      "type":"object",
      "properties": {
        "date_created":{"$ref":"#/$defs/timestamp"},
        "type":{"type":"string"},"recipient":{"$ref":"#/$defs/ref"},
        "owner":{"$ref":"#/$defs/ref"},"value":{"type":"string"},
        "dueDate":{"$ref":"#/$defs/timestamp"},"isOpen":{"type":"boolean"}
      }
    }
  }
}
```
