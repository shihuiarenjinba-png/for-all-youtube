# For All YouTube — OAuth information site

Public static pages for the For All YouTube channel-operations tool.

## Pages

After GitHub Pages is enabled for this repository:

- Homepage: https://shihuiarenjinba-png.github.io/for-all-youtube/
- Privacy Policy: https://shihuiarenjinba-png.github.io/for-all-youtube/privacy.html
- Terms: https://shihuiarenjinba-png.github.io/for-all-youtube/terms.html

## Enable GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for the Pages deployment to complete and open the homepage and privacy policy URLs above.

These pages do not contain OAuth client secrets, refresh tokens, or channel credentials.

## Google OAuth setup

In Google Auth Platform, set the homepage and Privacy Policy URLs above in the app's Branding configuration. The homepage describes the tool; the policy describes the YouTube data it handles. Confirm Google's current domain ownership requirements in Search Console before submitting a brand verification request.

Publishing this website does **not** change the OAuth app's publishing status. If the OAuth consent screen is in **Testing**, Google documents a 7-day refresh-token lifetime for external apps that request scopes beyond basic profile, email, and OpenID. Moving an app to production is a separate Google Cloud action and does not itself mean the app has completed Google's brand/scope verification. Do not describe the app as verified unless Google has approved it.

## Keep the pages accurate

Update the Privacy Policy whenever the OAuth scopes, execution environment, credential handling, data retention, or data sharing changes. In particular, keep statements about local execution and GitHub Actions consistent with the actual deployment.
