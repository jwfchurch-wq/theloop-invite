# The Loop Invite Handler

Vercel-hosted redirect service for deep linking group invites to The Loop app.

When a user visits `https://theloop-invite.vercel.app/join/INVITECODE`, they are redirected to the app via `theloop://join/INVITECODE`.

## How it works

- **Mobile (iOS/Android)**: Attempts to open the app via deep link. If the app is not installed, falls back to the app store after 1.5 seconds.
- **Desktop**: Shows a message prompting the user to open the link on their phone.

## Configuration

Update `public/join.html` with your actual App Store ID and Android package name before deploying.
