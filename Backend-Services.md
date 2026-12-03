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