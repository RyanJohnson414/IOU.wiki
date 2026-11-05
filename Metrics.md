# Metrics

The team’s collection plan maps the following measures to HEART. Verify event deployment in Firebase before reporting results.

| HEART dimension | Measure | Collection |
| --- | --- | --- |
| Happiness | Net Promoter Score | Ask for a 0–10 recommendation rating after the third settled slip. Subtract the percentage of detractors (0–6) from the percentage of promoters (9–10). |
| Engagement | IOU activity | Count unique users who view, send or settle a slip in Firebase Analytics. |
| Adoption | New accounts and first IOU | Compare Firebase Auth sign-ups with onboarding completion and first successful IOU creation. |
| Retention | Weekly active users | Compare weekly IOU-active users over time. Track repeat users separately when measuring cohort retention. |
| Task success | Create control CTR and settlement rate | Divide clicks by impressions and settled slips by total slips created. For settlement, validate that closed Firestore records represent settled IOUs before counting them. |

For the create-control experiments, log `iou_button_impression` when the control appears, `iou_button_click` when tapped, and `iou_created` after the Firestore write succeeds. Avoid putting account details or slip contents in event parameters.

[Team metrics plan](https://github.com/RyanJohnson414/IOU/blob/main/docs/METRICS.md)
