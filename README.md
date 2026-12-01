# AevNetwork

**Gaming Community & News Platform**

AevNetwork is a responsive, static-first gaming community and news frontend connected to the shared AevTools account/profile system through a Supabase Edge Function API.

## Current implementation
- Responsive home page and navigation for mobile, tablet, and desktop
- Shared AevTools account system: sign-in on AevNetwork and shared profile data
- Shared profile read/update, including nickname cooldown and appearance settings
- Community board posts, comments, and reporting controls
- Friend search, friend requests, acceptance/rejection, and removal
- Team creation, team applications, leader approval/rejection, friend invitations, membership management, and team chat
- AevNetwork-specific announcements, news, and update feeds
- Single-admin dashboard using the existing AevTools administrator authorization
- AevNetwork-only blacklist controls

## Not yet available
- Tournament and event management is not implemented yet. The page currently displays a notice that this feature is planned; do not treat tournament registration or participation as available.

## Use
1. If you do not have an account, open [AevTools](https://mylifereading6666-oss.github.io/AevTools/) and complete account registration there. You can also use AevTools to access account-related tools such as password reset.
2. Return to [AevNetwork](https://mylifereading6666-oss.github.io/AevNetwork/), open **アカウント**, and sign in with the same email address and password. AevTools and AevNetwork use the same account, but each site requires its own browser sign-in session.
3. Open **チーム・大会** and create a team. An active AevNetwork login session is required. If the session expires, sign in again from the AevNetwork **アカウント** page.

Profile settings are shared with AevTools. Nickname changes are limited to once every 14 days. See [Specifications and User Guide](guide.html) for feature-specific instructions.

## Documentation
- [Privacy Policy](privacy-policy.html)
- [Terms of Use](terms.html)
- [Specifications and User Guide](guide.html)
- [MIT License](LICENSE)

## Architecture and security
The browser calls the `aevnetwork-api` Supabase Edge Function. The function validates the signed-in user and checks the AevTools administrator status. The Supabase service-role key must remain in server-side function secrets and must never be added to browser code or committed to this repository. The AevNetwork blacklist is scoped to AevNetwork and does not disable the shared Supabase Auth account or AevTools.

## Local preview and deployment
Open `index.html` for a local static preview; online account and feed features require the deployed API and network connection. GitHub Pages deployment is configured in repository settings/workflows.

## Related service
[AevTools](https://mylifereading6666-oss.github.io/AevTools/) is the shared account and productivity-tool service.
