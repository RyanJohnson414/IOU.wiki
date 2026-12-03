# Development Guide

## Get started

1. Obtain access to the IOU repository, FlutterFlow main, and Firebase project `iou-app-91edc`.
2. For visual development, create a FlutterFlow feature branch from current main.
3. Use test accounts and verify which Firebase environment the branch uses. An editor branch is not automatically an isolated database.
4. For the exported app, clone the repository and use a Flutter stable SDK compatible with its current export.
5. Run the commands below in the exported app repository, not the separate FlutterFlow AI editing workspace.

```sh
flutter --version
flutter pub get
flutter analyze
flutter test
flutter run -d chrome
```

The pubspec allows Dart `>=3.0.0 <4.0.0`, but this broad constraint is not a tested Flutter version pin. Use the team's FlutterFlow export version when resolving compatibility.

Use a configured device target instead of Chrome when testing mobile behavior.

Confirm Firebase platform configuration and authorized web domains.

Do not commit private service-account credentials or CLI authentication stores.

## Feature branches and merging

1. Start one FlutterFlow branch for the story and record acceptance criteria.
2. Implement UI, actions, schemas, and custom code in FlutterFlow.
3. Save and create a commit on the feature branch.
4. Have main's latest editor changes committed too. FlutterFlow blocks merges when either branch has uncommitted changes.
5. Merge the feature branch into main using Version Control.
6. Review each conflict against both current main and the story. Retain unrelated newer work.
7. Verify affected screens, bindings, callable names, and collection fields on merged main.
8. Export updated main to GitHub, preserving repository documentation and tests.
9. Review the exported diff.
10. Deploy only the intended backend/app changes and run the two-account checks in the testing guide.

A FlutterFlow merge, GitHub commit, Cloud Function deployment, and app release are separate operations. One does not prove the others completed.

## Cloud Functions

In FlutterFlow, review the saved Cloud Functions source and use its Deploy control for the intended function.

Confirm the target project, deployment status, and logs.

For a controlled CLI deployment from the exported repository:

```sh
cd firebase/custom_cloud_functions
npm install
cd ..
firebase deploy --project iou-app-91edc --only functions:custom_cloud_functions:sendReminder
```

This example targets only sendReminder. Reconcile the inbox-write difference first.

Do not deploy all functions or rules merely to update one handler.

CLI authorization and project IAM must permit the requested operation. A successful build or upload alone is not a successful deployment.

Review rules and indexes separately before deployment. The exported permissive rules must not be treated as a verified production access model.

## Troubleshooting

| Symptom | First checks |
| --- | --- |
| Empty IOU list | Signed-in UID, Firebase project, owner/recipient references, query/index errors |
| Missing reminder button | FriendDetails card, owner identity, isOpen, settled status, recipient reference |
| Reminder error | Exact sendReminder name, ID token, caller ownership, last sent timestamp, function logs |
| Success without notification | pushSent value, preference, token registration, OS permission; inbox write presence |
| Merge blocked | Commit both branches in FlutterFlow Version Control |
| Missing field in exported Dart | Re-export latest main; live settleOfferSender is ahead of inspected GitHub schema |
| Analytics missing | DebugView, parameter types, initialization, event action actually reached |

## Maintain documentation

Update this wiki after meaningful exports or releases.

If maintaining a repository copy, keep the guides under `docs/` and link them from README.md. Repository links need `.md` extensions; wiki links use page names.

Record the inspected commit/date and distinguish source behavior from verified deployment behavior.

Retain the A–G course sections.

Review newer teammate edits before replacing documentation.