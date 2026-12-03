# Backend Services

| Service | Current source evidence |
| --- | --- |
| Firebase Auth | Email/password account flows and generated auth helpers; onUserDeleted removes users/{uid}. |
| Firestore | Three modeled collections, plus reminder audit/cooldown and token paths used by backend code. |
| Custom functions | checkEmail, checkUsername, usernameCheck, sendFriendRequest, respondToFriendRequest, and sendReminder. |
| Messaging | sendReminder reads recipient fcm_tokens and attempts notification/data payload delivery. |
| Firebase AI | FriendDetails Google agent supplies settlement recommendations. |
| Analytics | create_iou, slip_sent, and slip_settled action instrumentation. |
| Remote Config | create_iou_button_text with “New IOU” default. |
| Storage | Exported rules allow public reads under users/{userId} and owner-only writes there. |

## Creating an IOU and its inbox notification

```mermaid
sequenceDiagram
    participant Sender as Sender app
    participant DB as Cloud Firestore
    participant Recipient as Recipient app

    Sender->>DB: Create IOU with owner, recipient and pending status
    DB-->>Sender: IOU write completes

    Sender->>DB: Create notification with notifier=recipient and read=false
    DB-->>Sender: Notification write completes

    Note over Sender,DB: These are separate writes, not one transaction

    Note over Recipient,DB: When the recipient loads the inbox
    Recipient->>DB: Query notifications where notifier=current user reference
    DB-->>Recipient: Matching notification documents

    Note over Recipient: Display entries grouped into Today and Past

    Recipient->>DB: Delete selected notification on dismissal
    DB-->>Recipient: Delete completes
    Note over Recipient: Remove dismissed entry from local page state
```

This follows the exported SendIOU and Notifications actions.

Creating an inbox entry does not itself send an operating-system push notification. Loading the inbox is also separate from creating the entry.

Because creation uses separate writes, an IOU may exist without its notification if the second write fails.

The diagram does not imply that the inbox continuously refreshes when another user creates a record.

## Sending a reminder

```mermaid
sequenceDiagram
    participant App as Creditor app
    participant Auth as Firebase Auth
    participant Fn as sendReminder
    participant DB as Cloud Firestore
    participant FCM as Firebase Cloud Messaging

    App->>Auth: Get current ID token
    Auth-->>App: ID token
    App->>Fn: Send authenticated request with iouId

    Note over Fn: Require authenticated caller and valid IOU ID
    Fn->>DB: Read IOU, cooldown and user profiles in transaction
    Note over Fn,DB: Check owner, outstanding status, recipient and 24-hour cooldown

    alt Validation fails
        Fn-->>App: Return error without saving a reminder
    else Validation passes
        Fn->>DB: Atomically save reminder audit and cooldown timestamp
        DB-->>Fn: Transaction completes

        opt Recipient preference is not false
            Fn->>DB: Read recipient FCM tokens
            DB-->>Fn: Token documents

            opt Tokens are available
                Fn->>FCM: Send reminder to unique tokens in batches
                FCM-->>Fn: Send results or error
            end
        end

        Note over Fn: Push failure does not undo the saved reminder
        Fn-->>App: Return recipientName, pushSent and reminderId
        Note over App: Show result in sender snackbar
    end
```

The reminder diagram represents the inspected GitHub function source.

That exported function writes the reminder audit and cooldown, but does not create an inbox notification. An earlier integration included that inbox write; the saved FlutterFlow source and current deployment must be compared before treating it as current behavior.

`pushSent` indicates FCM send success, not proof that the recipient saw or read the notification.

The client has a 12-second timeout. A timeout can occur after the backend has saved the reminder, so a retry may encounter the cooldown.

These diagrams describe backend and data operations, not UI navigation.

## Deployment layout

`firebase/firebase.json` defines two function codebases:

- `custom_cloud_functions`
- `functions`

The custom package specifies:

- Node 22
- firebase-admin ^11.8.0
- firebase-functions ^4.3.1

Its index initializes Admin once and exports the six handlers. Individual custom function files should not initialize a second default app.

The generic functions source includes an Auth deletion trigger that deletes the user's profile.

It does not establish cascading removal of friendships, IOUs, notifications, audits, or storage files. Verify deletion requirements separately.

## Exported Firestore rules

| Collection | Exported access |
| --- | --- |
| IOUs | create/read/write allowed unconditionally; delete has a separate false rule |
| notifications | create/read allowed unconditionally; write false; delete allowed to any authenticated user |
| users | reads public; create/write/delete restricted to matching authenticated UID |

Firestore grants access if any applicable allow condition succeeds.

Consequently, IOUs' `allow write: if true` also permits deletes despite its separate false delete line.

These exported rules are not a participant-only access policy. The deployed rules were not checked in this documentation pass.

No explicit client rules are present for reminder audit/cooldown or fcm_tokens paths.

Admin SDK function access bypasses client rules. Token registration behavior must be tested separately.

## Deployment drift

The inspected export's sendReminder only writes audit/cooldown, while an earlier deployment in this project included an inbox write.

The currently deployed function was not rechecked here.

Before redeploying, compare FlutterFlow's saved source, GitHub export, and deployed implementation so an export does not remove inbox integration.

Firebase hosting configuration points at `public`. This alone does not establish a working web release artifact or deployed site.

See [Development Guide](Development-Guide) for targeted deployment steps and [Testing and Known Gaps](Testing-and-Known-Gaps) for release verification.

## Verification basis

The request diagrams were checked December 3, 2026 against GitHub main at `8096883`. Application code was unchanged from the inspected export at `b81d6b4`.

No real notifications were sent and no backend deployment was performed as part of this diagram update.