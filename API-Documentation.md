# API Documentation

| Call | Method | Endpoint | Configured input |
| --- | --- | --- | --- |
| usernameCheck | GET | `https://us-central1-iou-app-91edc.cloudfunctions.net/usernameCheck` | `username` (String) |

The function supports username checking. The snapshot identifies the variable but does not expose its HTTP mapping, configured headers, authentication, or response mappings. Check the FlutterFlow API Calls configuration before assuming the variable is passed as a query parameter. Confirm the success, unavailable username, invalid input and service failure cases before changing the onboarding action.

The following JSON Schema describes the configured FlutterFlow call variables.

```json
{"type":"object","required":["username"],"properties":{"username":{"type":"string"}}}
```

A response JSON Schema requires the function source or a verified response sample. Review the deployed contract before depending on status codes or body fields.
