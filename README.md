# sambhur-pages

The static pages served at **https://app.sambhur.com** with GitHub Pages.

- `bank/callback.html` (served as `/bank/callback`): where the bank sends the user back after MitID, as registered with Sambhur's application at Enable Banking. It forwards `code` and `state` to the user's own Sambhur, whose address Sambhur's server put at the start of `state` (base64url). Only `localhost`, `127.0.0.1`, home-network addresses and `*.sambhur.com` are allowed. Nothing is stored, logged or sent anywhere else, and a content security policy allows only the page's own script.
- `CNAME`: the custom domain.

The source lives in the main repository under `pages/`; copy changes from there. The repository must be public for GitHub Pages on the free plan; nothing in it is secret.

DNS at Hostpoint: a `CNAME` record `app` → `sambhur.github.io.`
