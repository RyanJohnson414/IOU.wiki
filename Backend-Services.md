# Backend Services

| Service | Observed configuration | Where to verify |
| --- | --- | --- |
| Authentication | Login and SignUp use email and password controls. | FlutterFlow Authentication and Firebase Authentication providers. |
| Cloud Firestore | IOUs and users collections support dashboard and friend features. | Firebase console, including collection indexes and deployed Rules. |
| Cloud Functions | usernameCheck is configured as an HTTP GET call in us-central1. | FlutterFlow API Calls and the Firebase project's Functions view for code ownership, deploy commands and logs. |
| Analytics | No collection configuration was available in the snapshot. | Firebase Analytics and FlutterFlow action instrumentation. See [Metrics](Metrics) for the proposed plan. |
| A/B testing and Remote Config | The repository documents planned experiments and Remote Config keys. | Firebase A/B Testing and Remote Config. |
| Messaging | users.notifications is a Boolean preference. Delivery configuration was unavailable. | FlutterFlow notification settings and Firebase Cloud Messaging. |

## Firestore security

Verify deployed rules with two test users before release. Check that signed-out clients cannot access private records, that an unrelated user cannot read or change a slip, and that clients cannot change a slip's owner to gain access. Check which profile fields must be searchable for friend discovery and which should stay private. These are test cases to run against the deployed rules, whose source was unavailable in the snapshot.

## Planned experiments

The repository describes four Firebase A/B Testing experiments. Check the Firebase console for deployment status and results.

| Experiment | Remote Config | Evaluation |
| --- | --- | --- |
| Highlight the Create IOU icon with a circular background | `highlight_create_icon` | Create control CTR, adoption and successful IOU creation |
| Compare sign-up button wording | Sign-up button text, key unspecified | New sign-ups by variant |
| Compare +IOU with +New IOU | `create_iou_button_text` | Create control CTR and successful IOU creation |
| Compare personalized and standard welcome text | `welcome_message` | First IOU creation, engagement and first-session completion |

[Team experiment plans](https://github.com/RyanJohnson414/IOU/blob/main/docs/ABTEST.md) · [Firebase project](https://console.firebase.google.com/project/iou-app-91edc/overview)

