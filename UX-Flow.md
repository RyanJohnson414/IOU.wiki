# UX Flow

```mermaid
flowchart TD
    LandingPage --> Login
    LandingPage --> SignUp
    Login --> Dashboard
    Login --> SignUp
    SignUp --> Login
    SignUp --> Dashboard
    SignUp --> onboarding --> Settings
    Settings --> Dashboard
    Settings --> LandingPage
    Dashboard --> SendIOU
    Friends --> friendRequests
    Friends --> SendIOU
    friendRequests --> SendIOU
```

Dashboard is marked as the initial page in the snapshot. The navigation bar links Dashboard, Friends and Settings. FriendDetails has no incoming or outgoing page action in the extracted graph.

## Screen wireframes

These schematic layouts show the visible controls or components captured in the project snapshot.

```text
LandingPage   [ IOU                 ] [ Login ] [ Sign up ]
Login         [ Email               ] [ Password ] [ Log in ]
SignUp        [ Email               ] [ Password ] [ Sign up ]
onboarding    [ Username            ] [ Error text ] [ Continue ]
Dashboard     [ Section header      ] [ IOU item ... ] [ Bottom nav ]
SendIOU       [ Top bar             ] [ Slip type tabs ] [ Fields ] [ Submit ]
Friends       [ Search              ] [ Friend row ... ] [ Requests ] [ Bottom nav ]
friendRequests[ Top bar             ] [ Request section ] [ Request card ... ]
FriendDetails [ Friend details      ] [ IOU item ... ] [ Bottom nav ]
Settings      [ Sections            ] [ Settings items and switches ] [ Bottom nav ]
```
