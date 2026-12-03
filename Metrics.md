# Metrics

## Instrumentation present in the export

| Signal | Trigger / storage | Interpretation |
| --- | --- | --- |
| create_iou | Dashboard create-button tap | Start of the creation flow, not successful creation |
| slip_sent | After SendIOU writes the IOU and inbox entry | Successful completion of those client actions |
| slip_settled | Settlement acceptance path | Acceptance event; a single event may settle multiple slips |
| NPSscore / NPScomment / NPSprompted | User document, on NPS submission | Latest stored response and prompt-completion flag |
| create_iou_button_text | Remote Config string; default “New IOU” | Create-button wording on Dashboard, Friends, and FriendDetails |

Remote Config initializes at startup, uses a one-minute fetch timeout and one-hour minimum fetch interval, then fetches and activates.

Source presence does not prove a console experiment is running.

## NPS behavior

The NPS trigger is at least three total loaded slips, not three settled slips as the old wiki stated.

Submission writes asynchronously and closes the dialog. Verify persistence and repeat-prompt behavior on failed writes.

NPS is calculated as:

`Percentage of promoters (9–10) − percentage of detractors (0–6)`

Scores of 7–8 are passive responses and remain part of the total response count.

Do not count an absent score as zero.

## HEART reporting

| Dimension | Suggested measure | Qualification |
| --- | --- | --- |
| Happiness | Net Promoter Score | Use actual responses. |
| Engagement | Users creating or settling slips | Verify event delivery and deduplication first. |
| Adoption | New accounts reaching their first completed IOU | Requires a defined signup/onboarding funnel. |
| Retention | Users returning to create or settle in subsequent weeks | Define cohort and active-user criteria consistently. |
| Task success | Successful creations and settlement outcomes | Client events and document counts measure different things. |

## Measurement limitations

No verified impression event was found for create-button click-through rate. Taps alone cannot supply its denominator.

The older planned event names `iou_button_impression`, `iou_button_click`, and `iou_created` are not the names observed in the current action paths.

The two slip events include a `user` parameter supplied as a DocumentReference. Check Analytics DebugView for accepted types and delivery before using the results.

Prefer aggregate or appropriately pseudonymous analysis and avoid recording slip text in analytics.

This documentation update does not report experiment outcomes or production metrics.