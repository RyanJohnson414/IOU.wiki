# UX Flow

## Main journeys

| Area | User journey and implementation |
| --- | --- |
| Account | LandingPage, SignUp, Login, and onboarding provide entry/account flows. Login offers password reset; Settings exposes password change and sign-out. |
| Dashboard | Lists the current user's sent/received IOUs, shows a notification count, and opens SendIOU from the create button. |
| Friends | Search users/friends, send a request, and open friendRequests to accept or decline incoming requests. Open FriendDetails for the relationship's slips. |
| SendIOU | Choose a friend, monetary/non-monetary type, title, description, due date, value where relevant, and notes. Submission creates the slip and then a recipient inbox record. |
| FriendDetails | Loads both directions of IOUs between two users, displays an AI suggestion, and uses IouItemAe8c4964 for settlement and reminders. |
| Settlement | Open settleUpPopup, propose text and/or related slips, then review through settleRequestReview. Acceptance settles the relevant slips; rejection returns the primary slip to pending. |
| Notifications | Load the recipient's inbox, group Today/Past, and dismiss individual notifications. |
| Settings | Notification preference, password change, and sign-out. |
| Feedback | Dashboard opens NPSpop_up after at least three loaded slips if NPSprompted is not true. Submission writes the score, comment, and prompted flag. |

## Settlement states

```mermaid
stateDiagram-v2
    [*] --> pending_settle: Create IOU
    pending_settle --> pending_settle_offer: Submit offer
    pending_settle_offer --> settled: Accept offer
    pending_settle_offer --> pending_settle: Reject offer
```

The exported acceptance path writes `status: settled`. Do not assume it also sets `isOpen: false`.

The reminder checks both fields and rejects settled status.

Rejection clears offer text and offered-slip references.

Live FlutterFlow also has `settleOfferSender`, so refresh the export before modifying participant-specific controls.

## Reminder experience

The Send Reminder button is wired into the FriendDetails IOU component in the inspected export.

It appears only for the signed-in owner of an open, non-settled IOU with another recipient. It disables during sending and shows a snackbar to the sender.

A server attempt may send an operating-system push if the recipient permits notifications and has registered FCM tokens.

Push delivery is separate from an in-app inbox entry. The exported sendReminder function does not create that entry.

Recipient foreground presentation and tapping a push to open its IOU require device verification.

## Inbox behavior

The inbox queries by recipient reference and stores the result in page state.

Dismissal deletes the notification document and removes the local item.

Tiles currently receive `isRead: false`; this is not a verified mark-as-read implementation.

Dashboard's unread count filters `read != true`.

Revisit/reload behavior, grouping around midnight, and badge updates should be included in testing.