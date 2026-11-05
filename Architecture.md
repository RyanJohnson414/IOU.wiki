# Architecture

```mermaid
flowchart LR
    Dev[FlutterFlow editor] --> App[Flutter and Dart client]
    App --> Auth[Authentication flows]
    App --> FS[(Cloud Firestore)]
    App --> Fn[HTTPS usernameCheck function]
    FS --> U[users]
    FS --> I[IOUs]
```

The dashboard queries IOUs and renders them with IouItem. Friends and friendRequests query users and render FriendRow2 and RequestCard. The custom Dart function filterFriends takes a list of user records and a search string and returns a filtered list. SendIOU keeps the selected slip type in page state.

## Development and release

1. Open IOU-App in FlutterFlow and confirm the project ID is `i-o-u-app-19d8h0`. Use a development branch and a test account.
2. In a FlutterFlow AI workspace, use `context/` for navigation and schema, `lib/flutterflow_project.dart` for typed project references, and `dsl/` for edit scripts. Refresh the project context after edits from the editor.
3. Preview the app and smoke-test sign-up, username onboarding, login, friend search, friend requests, slip creation and dashboard visibility using two test accounts. Check invalid usernames and empty lists.
4. If working from a FlutterFlow code export, use its `pubspec.yaml` with `flutter pub get` and `flutter run` on a configured target. The AI workspace pubspec belongs to the editing tools.
5. Verify the target environment, Firestore rules and the configured username endpoint before deploying from FlutterFlow. The snapshot does not identify the team's release targets or CI workflow.

If the dashboard appears empty, check the signed-in user, Firestore project, query filters and rules. If onboarding fails, inspect the usernameCheck network request before investigating navigation.
