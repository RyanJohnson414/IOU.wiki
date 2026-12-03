# API Documentation

Firebase project: `iou-app-91edc`.

The configured username HTTP endpoint and reminder endpoint use `us-central1`.

Contracts below come from `firebase/custom_cloud_functions/`.

## Endpoints

| Function | Transport and input | Result | Access / errors |
| --- | --- | --- | --- |
| usernameCheck | HTTP GET; query `username` or first path segment | JSON `{"taken":true}` or false | No auth check in handler. 400 for missing username; 500 for query failure. |
| checkUsername | Callable; `{username: string}` | String `"true"` if taken, otherwise `"false"` | No auth check; invalid-argument if empty. |
| checkEmail | Callable; `{email: string}` | String `"true"` if found, otherwise `"false"` | No auth check; invalid-argument if empty. |
| sendFriendRequest | Callable; `{targetUid: string}` | Human-readable status string | Auth required; invalid-argument for empty/self; not-found for missing target. |
| respondToFriendRequest | Callable; `{senderUid: string, accept: boolean}` | Accepted, declined, or no-longer-exists status string | Auth required; invalid-argument for empty/self sender. |
| sendReminder | Callable; `{iouId: string}` | `{recipientName, pushSent, reminderId}` | Auth, owner, outstanding IOU, valid recipient, and cooldown checks. |

Availability inputs are trimmed and lowercased.

Callable availability results are strings, unlike the HTTP endpoint's Boolean.

These checks are lookups, not a transactional reservation of usernames or emails.

## Reminder request

The custom widget sends the callable protocol over HTTP:

```http
POST https://us-central1-iou-app-91edc.cloudfunctions.net/sendReminder
Authorization: Bearer <current Firebase ID token>
Content-Type: application/json

{"data":{"iouId":"<IOU document ID>"}}
```

The widget reads the callable response's `result` object or an `error` object.

It has a 12-second timeout. A timeout does not prove the transaction failed; a retry may encounter the cooldown.

| Error | Meaning |
| --- | --- |
| unauthenticated | No authenticated caller |
| invalid-argument | ID fails the 1–128 alphanumeric, underscore, or hyphen check |
| permission-denied | IOU is missing or caller is not owner |
| failed-precondition | Closed/settled IOU, invalid/self recipient, or missing recipient profile |
| resource-exhausted | Last reminder was less than 24 hours ago |

On success, the transaction creates an audit and updates cooldown.

Push follows in batches of up to 500 unique tokens.

`pushSent: true` means at least one FCM send succeeded. It is not a read receipt.

False may mean disabled preferences, missing tokens, or a push failure.

The exported function has no notifications collection write. Do not promise an inbox fallback from this source.

## Friendship behavior

Sending adds the caller's UID to the target's friendRequests.

Accepting removes the request and adds reciprocal user references to friends in a transaction.

Declining removes the request only.

A stale response returns a status string rather than throwing.

The sender's duplicate-friend check uses string `includes(target)`, although accepted friends are references. Include already-friends behavior in tests before relying on that check.

## AI suggestion interface

FriendDetails calls `callAiAgent` with provider `GOOGLE`, agent name `settleUp`, and a prompt from unresolved slips.

In this export, the Google branch uses Firebase AI chat support with embedded agent configuration. It is not one of the six custom function exports.

Suggestions do not themselves settle records.

Verify who owes whom: the exported prompt text describes owner as owing recipient, while sendReminder treats owner as the creditor.