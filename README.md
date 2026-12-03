# Workspace Automation: public pages

Static site hosted on GitHub Pages. It holds the public pages that Google Cloud asks for on the OAuth consent screen
(Google Auth Platform → Branding) and during app verification.

Live site: https://jeremy-jouffroy.github.io/workspace-automation-app/

| Page | URL | Use in Google Cloud Console |
| --- | --- | --- |
| Home | `/` | Application home page |
| Privacy Policy | `/privacy.html` | Application privacy policy link |
| Terms of Service | `/terms.html` | Application terms of service link |
| Data deletion | `/data-deletion.html` | Linked from the privacy policy |
| Logo | `/assets/logo.svg` | Export a 120×120 PNG for the app logo |

## Edit

Plain HTML and CSS, no build step. Edit the `.html` files and push to `main`. Pages redeploys within a minute or two.
When you change the policy, update the "Last updated" date in `privacy.html` and `terms.html`.

The privacy policy lists every Google service the app might use (Sign-In, Drive/Sheets/Docs, Gmail, Calendar, Ads,
Analytics, Business Profile). Remove the rows for services you do not request: Google's reviewers check that the policy
matches the scopes you ask for.

## Google Cloud consent screen checklist

1. **Branding**: app name `Workspace Automation`, support email, logo, and the three links above.
2. **Authorized domain**: `jeremy-jouffroy.github.io`. Google asks you to prove you own it in
   [Search Console](https://search.google.com/search-console). A GitHub project site lives under a sub-path, so the
   verification file has to sit at the root of `https://jeremy-jouffroy.github.io/`. That means creating a
   `jeremy-jouffroy.github.io` repository with the `googleXXXX.html` file in it, or using a custom domain for this site.
3. **Audience**: while the app is in *Testing* or is *Internal*, no verification is needed (Testing allows up to 100 listed
   test users; refresh tokens expire after 7 days).
4. **Scopes**: Gmail, Drive (full) and some other scopes are *restricted*. Publishing to *In production* for external users
   then needs a yearly CASA security assessment. For personal use, keeping the app in Testing avoids this.
