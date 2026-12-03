# Architecture

## System structure

```mermaid
flowchart LR
    Studio[FlutterFlow main and feature branches] --> Export[GitHub Flutter export]
    Export --> Client[Flutter client]
    Client --> Auth[Firebase Authentication]
    Client --> Store[(Cloud Firestore)]
    Client --> Functions[Callable and HTTP functions]
    Functions --> Store
    Functions --> Push[Firebase Cloud Messaging]
    Client --> AI[Firebase AI / Google agent]
    Client --> Analytics[Firebase Analytics]
    Client --> Config[Remote Config]
```

The client uses generated StatefulWidgets and page models, Firestore record classes, Firebase Auth, and GoRouter.

Much of the app writes Firestore directly. Cloud Functions handle friend requests, availability checks, and reminders. UI visibility checks do not replace database authorization.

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

Keep repository documentation under `docs/`, retain it across exports, and update this wiki with each meaningful release.

Setup and branch procedures are in [Development Guide](Development-Guide).