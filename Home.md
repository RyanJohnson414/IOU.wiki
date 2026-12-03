# IOU developer wiki

Updated December 3, 2026.

IOU helps friends track monetary and non-monetary obligations, propose settlements, and send reminders. FlutterFlow owns the visual app; the GitHub repository contains the exported Flutter/Dart client and Firebase backend source.

## Documentation map

| Section | Guide |
| --- | --- |
| A. Overview | This page |
| B. Architecture | [Architecture](Architecture) |
| C. UX flow | [UX Flow](UX-Flow) |
| D. Database schema | [Database Schema](Database-Schema) |
| E. Metrics | [Metrics](Metrics) |
| F. API documentation | [API Documentation](API-Documentation) |
| G. Backend services | [Backend Services](Backend-Services) |
| Developer onboarding and release | [Development Guide](Development-Guide) |
| Testing and remaining verification | [Testing and Known Gaps](Testing-and-Known-Gaps) |

## Current features

- Email/password account flows, username onboarding, password reset/change, and sign-out.
- Friend search, requests, acceptance, and rejection.
- Dashboard and friend-specific IOU lists.
- Monetary and non-monetary slip creation.
- Settlement proposals using text or related slips, with review, acceptance, and rejection.
- AI settlement suggestions on FriendDetails.
- Recipient inbox with Today/Past grouping and dismissal.
- Creditor-only reminders with a server-side 24-hour cooldown and optional push delivery.
- Notification preferences, NPS feedback, Analytics events, and configurable create-button wording.

A feature being present in source does not mean it has passed device testing. See Testing and Known Gaps for the verification checklist.

## Evidence and freshness

This documentation compares the GitHub app export at commit `b81d6b470cfd241adfb74ef5d597cbef111a0851` with read-only inspection of FlutterFlow main on December 3, 2026.

FlutterFlow main reports:

- 11 pages
- 72 components
- Three modeled collections
- Three custom functions
- Two custom actions
- One custom widget

The sources are not identical. Live FlutterFlow includes the IOU field `settleOfferSender`, while the inspected GitHub record class does not.

Detailed runtime behavior in these guides refers to the inspected export unless explicitly labeled live. Deployed Firebase code, rules, experiment results, and actual device delivery were not reverified during this documentation update.

An earlier reminder inbox patch must not be assumed present in the current export.

## Project links

- [GitHub repository](https://github.com/RyanJohnson414/IOU)
- [Inspected app export](https://github.com/RyanJohnson414/IOU/tree/b81d6b470cfd241adfb74ef5d597cbef111a0851)
- [FlutterFlow main](https://app.flutterflow.io/project/i-o-u-app-19d8h0)
- [Firebase project](https://console.firebase.google.com/project/iou-app-91edc/overview)