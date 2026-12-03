# Database Schema

Cloud Firestore uses case-sensitive collection and field names.

Dates below are Firestore timestamps. References are native DocumentReference values, not UID strings.

## Stored relationships

```mermaid
flowchart LR
    IOU[("IOUs")]
    User[("users")]
    Inbox[("notifications")]
    Audit[("iouReminders")]
    Cooldown[("iouReminderCooldowns")]
    Tokens[("users / uid / fcm_tokens")]

    IOU -->|"owner: user reference"| User
    IOU -->|"recipient: user reference"| User
    IOU -->|"settleOfferSlips: IOU references"| IOU

    User -->|"friends: user references"| User
    User -.->|"friendRequests: UID strings"| User
    User -->|"slips: IOU references"| IOU

    Inbox -->|"notifier: receiving user reference"| User

    Audit -->|"iou: IOU reference"| IOU
    Audit -->|"sender and recipient: user references"| User

    Cooldown -.->|"Document ID matches IOU ID"| IOU
    User -.->|"Contains token subcollection"| Tokens
```

Solid arrows represent stored document-reference fields. Dashed arrows represent UID strings, matching document IDs, or subcollection containment.

These are database relationships, not screen-navigation paths. References do not automatically enforce permissions or cascading deletion.

The diagram includes the exported schema and the reminder function's supporting collections.

`users.slips` is a declared field, but Dashboard queries IOUs by owner and recipient.

The exported notification model does not declare an IOU reference, so that relationship is not shown.

## users/{uid}

| Type | Fields |
| --- | --- |
| String | email, username, uid, phone_number, full_name, photo_url, NPScomment |
| Timestamp | created_time |
| Boolean | notifications, NPSprompted |
| Integer | NPSscore |
| List of users references | friends |
| List of IOUs references | slips |
| List of UID strings | friendRequests |

Friend requests store sender UID strings. Accepted friendships store user document references. Do not interchange them.

The `notifications` Boolean is the user's preference. It is separate from the top-level notifications collection.

The client record getter defaults a missing preference to false. sendReminder treats only explicit false as disabled, so missing values deserve testing.

## IOUs/{id}

| Type | Fields |
| --- | --- |
| Timestamp | date_created, dueDate |
| users reference | owner, recipient |
| String | type, description, status, notes, title, settleOfferText |
| Number (Dart double) | monetaryValue |
| Boolean | isOpen |
| List of IOUs references | settleOfferSlips |

Creation assigns the signed-in user to owner and the selected friend to recipient. The reminder contract treats owner as the person owed.

Type values in the export:

- `monetary`
- `non-monetary`

Status values:

- `pending_settle`
- `pending_settle_offer`
- `settled`

The old wiki's `value` string is not part of the inspected current record class. Monetary slips use `monetaryValue`.

Live FlutterFlow also lists `settleOfferSender`. Its field type and runtime export need confirmation before migration or integration work. It is therefore not included in the relationship diagram.

## notifications/{id}

| Field | Type | Meaning |
| --- | --- | --- |
| title | String | Inbox heading |
| description | String | Message body |
| date | Timestamp | Used for grouping and relative time |
| read | Boolean | New entries are false |
| notifier | users reference | Recipient whose inbox should show the entry |

Despite its name, `notifier` identifies the receiving user, not the sender.

New-IOU notifications are written by SendIOU.

The current exported reminder function does not populate this collection. Extra reminder linkage fields from an earlier deployed integration are not modeled by NotificationsRecord in this export.

## Function-owned data

| Path | Fields / use |
| --- | --- |
| iouReminders/{id} | iou, sender, recipient references and sentAt timestamp; reminder audit |
| iouReminderCooldowns/{iouId} | sentAt timestamp; 24-hour limit per IOU |
| users/{uid}/fcm_tokens/{tokenDoc} | fcm_token string read by sendReminder |

These paths are used by function source but are not among FlutterFlow's three modeled top-level collections.

Audit creation and cooldown update occur in one transaction. Push delivery happens afterward.

## Consistency and authorization

SendIOU's IOU and notification writes are separate. Settlement can update multiple slips sequentially.

Test interrupted operations; source does not establish atomicity for those client flows.

Index definitions live in `firebase/firestore.indexes.json`.

The exported rules are described in [Backend Services](Backend-Services). Schema and UI filters do not enforce ownership.

## Verification basis

Checked December 3, 2026 against the inspected GitHub export and the live FlutterFlow collection inventory.

Differences between those sources are explicitly identified above. This page does not claim that deployed rules or existing production documents were inspected.