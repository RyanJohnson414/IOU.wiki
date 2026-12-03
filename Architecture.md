# Architecture

## System structure

```mermaid
flowchart TB
    App["IOU Flutter app"]

    Auth["Firebase Authentication"]
    DB[("Cloud Firestore")]
    Fn["Cloud Functions"]
    AI["Firebase AI Logic / Vertex AI"]
    RC["Remote Config"]
    Events["Firebase Analytics"]
    FCM["Firebase Cloud Messaging"]
    Device["Recipient device"]

    App -->|"Sign up, sign in, password operations"| Auth
    Auth -->|"Session and ID token"| App

    App -->|"Read and write users, IOUs, inbox and feedback"| DB
    DB -->|"Query results and document updates"| App

    App -->|"Availability checks, friend requests, reminders"| Fn
    Fn -->|"Validate requests; read and write data"| DB
    Fn -->|"Result or error"| App

    App -->|"Unsettled IOU information"| AI
    AI -->|"Settlement suggestion"| App

    RC -->|"Create-button wording"| App
    App -->|"Creation and settlement events"| Events

    Fn -->|"Reminder push when enabled and tokens exist"| FCM
    FCM -.->|"Delivery depends on device and permission"| Device
```

This diagram shows how the running app communicates with its services. FlutterFlow and GitHub belong to the development process; they do not process users' requests at runtime.

The client uses generated StatefulWidgets and page models, Firestore record classes, Firebase Authentication, and GoRouter.

The app accesses Firestore directly for many operations. Cloud Functions handle specific backend operations rather than every database request.

AI provides settlement suggestions. It does not automatically settle IOUs.

The diagram reflects inspected source code, not proof that every service has passed production testing.

## Source map

| Path | Responsibility |
| --- | --- |
| `lib/main.dart` | Startup, Firebase, and Remote Config initialization |
| `lib/pages/` | Eleven page widgets and their state models |
| `lib/components/` | Shared controls, IOU cards, settlement dialogs, notification tiles, and NPS |
| `lib/flutter_flow/nav/nav.dart` | Generated routing |
| `lib/backend/schema/` | Typed users, IOUs, and notifications records |
| `lib/backend/ai_agents/` | Google/Firebase AI invocation and chat support |
| `lib/custom_code/functions/` | filterFriends, getFirstName, and getAgentPrompt |
| `lib/custom_code/actions/` | getFriendDocs and getSlipsFromRefs |
| `lib/custom_code/widgets/iou_reminder_button.dart` | Reminder visibility, request, and sender feedback |
| `firebase/custom_cloud_functions/` | Six exported custom functions |
| `firebase/functions/` | Generated functions, including auth-user deletion cleanup |
| `firebase/` | Rules, indexes, and deployment configuration |
| `test/widget_test.dart` | Placeholder test, not feature coverage |

## Data flow

Dashboard loads slips for which the signed-in user is owner or recipient.

FriendDetails narrows this to the two selected users and prepares an AI suggestion.

SendIOU writes an IOU and then a recipient notification as separate client writes.

Settlement review updates the selected slip and, on acceptance, related offered slips.

Notifications loads documents where `notifier` equals the signed-in user's reference. Despite its name, `notifier` means the receiving user.

The reminder widget separately invokes `sendReminder`. See [API Documentation](API-Documentation) for its contract and inbox limitation.

## Editing boundary

Make UI, action, and schema changes in FlutterFlow, then export them to GitHub.

Editing generated Dart alone does not update FlutterFlow and can be overwritten by a later export.

Keep repository documentation under `docs/` if maintaining a repository copy, retain it across exports, and update this wiki with each meaningful release.

Setup and branch procedures are in [Development Guide](Development-Guide).

## Verification basis

Checked December 3, 2026 against GitHub main at `8096883`. Application code was unchanged from the inspected export at `b81d6b4`; the intervening changes were to README.md.

This page describes source wiring. It does not establish the current deployment status of every service.