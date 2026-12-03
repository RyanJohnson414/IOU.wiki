# Testing and Known Gaps

## Verification status

This documentation update performed static source review and read-only FlutterFlow inspection.

It did not:

- Run Robo tests
- Send real reminders
- Verify device push
- Deploy functions
- Check deployed security rules

The current exported `test/widget_test.dart` only asserts `1 + 1 == 2`. Passing it proves the test runner starts, not that a user story works.

Earlier local reminder mocks are not present as a regression suite in the inspected GitHub tree.

## Acceptance matrix

Use two participant accounts A/B, an unrelated account C, and a signed-out session.

Capture the app/export revision, target environment, device, expected result, actual result, and evidence.

| Area | Cases and expected result |
| --- | --- |
| Accounts | Valid signup/login; duplicate/empty availability inputs; invalid password; reset/change password; sign-out |
| Friends | A requests B; B accepts or declines; reciprocal references after acceptance; duplicate/self/unknown target; stale requests |
| Create IOU | Monetary and non-monetary; required/invalid inputs; owner/recipient and value correctness; recipient inbox entry; interrupted second write |
| Settlement | Text/slip offers; correct reviewer; acceptance updates all intended slips; rejection clears offer and restores pending; retry after partial failure |
| Reminder authorization | Only creditor succeeds; debtor/C/signed-out denied; closed/settled/self/missing recipient denied |
| Reminder cooldown | First valid request creates one audit; immediate retry denied; concurrent requests do not duplicate; eligible again after 24 hours |
| Delivery | Enabled preference and valid token; disabled preference; absent/expired token; foreground/background; inspect inbox independently from push |
| Inbox | Recipient isolation; Today/Past boundary; dismissal; reload/badge consistency; read-state behavior |
| AI | Correct debt direction, both participants, settled slips excluded, non-monetary slips, empty data, and AI failure |
| NPS/metrics | Prompt at three total slips; persistence and no repeat after submission; DebugView event names/types; Remote Config default/variant |
| Rules | Signed-out/C access attempts against IOUs, profiles, notifications, token registration, and deletion |

Robo testing can find navigation crashes and layout problems.

Permission, cooldown, multi-user settlement, and delivered-push assertions require deterministic tests or manual two-account evidence.

## Concrete gaps to verify before release

### 1. Reminder inbox source drift

The exported function lacks a notifications write. Compare deployed and saved FlutterFlow source before redeployment.

### 2. Permissive exported rules

IOUs are publicly writable, notifications publicly readable/creatable, and any authenticated user can delete a notification.

These are source findings, not a claim about current deployed rules.

### 3. Schema drift

Live FlutterFlow lists settleOfferSender, which is absent from the inspected GitHub record class.

### 4. AI debt direction

getAgentPrompt says owner owes recipient, whereas reminder ownership treats owner as creditor.

Validate the intended semantics and suggestion output.

### 5. Friend duplicate detection

Sending checks a UID string against the friends list, which acceptance fills with document references.

### 6. Inbox read state

Tiles receive literal false; dismissal deletes documents.

No verified mark-as-read flow is established by these paths.

### 7. Partial client writes

IOU/inbox creation and multi-slip settlements are not one transaction in the inspected export.

### 8. Evidence coverage

The placeholder test and source review do not establish release readiness.

Record Robo/device and rules-test outcomes.

These findings document current evidence. They are not fixes made by this documentation update.