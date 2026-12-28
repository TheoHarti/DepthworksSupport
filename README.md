# Depthworks support

Support page for Depthworks app, published by FindusLab.

The static site in `docs/` contains the support page and the privacy policy for
Google Play, Apple's App Store, and the in-game settings link. It uses
plain HTML and CSS: no build step, JavaScript, analytics, ads, remote fonts, or
cookie banner is needed for the site's own content.

## Publish with GitHub Pages

1. Commit and push the site files to `main` in this repository.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose **main** and **/docs**, then **Save**.
5. Wait for the Pages deployment to finish and check both public URLs below.

GitHub Pages serves this public repository over HTTPS. Future pushes to `main`
update the site automatically. `docs/.nojekyll` keeps it a plain static site.

| Where to use it | URL after publishing |
| --- | --- |
| Google Play privacy policy | https://theoharti.github.io/DepthworksSupport/privacy/ |
| App Store privacy policy | https://theoharti.github.io/DepthworksSupport/privacy/ |
| App Store support URL / general support | https://theoharti.github.io/DepthworksSupport/ |

The app's **Settings → Privacy policy** opens the same privacy URL. The policy
must be publicly accessible before submitting the app to a store. Store Data safety / App Privacy questionnaires are
separate submissions; the policy URL does not fill them out automatically.

## Maintain the policy

- Developer/controller: **Theodor Hartleitner (FindusLab)**, a project alias, not a company, Austria.
- Public support/privacy email: **findus.lab@gmail.com**.
- Intended audience: general audience, not specifically directed at children.
- Policy text: `docs/privacy/index.html`; update the date when changing it.
- Shared appearance: `docs/styles.css`; support copy: `docs/index.html`.
- Keep the policy synchronized with the app's actual SDKs, services, permissions,
  and support practices.
- Confirm the store audience/age settings match the intended audience.

## Basis for the current disclosures

The December 2026 policy was written against the app's current implementation:

- `GameSaveRepository` and the save platform implementations keep saves,
  preferences, and recovery snapshots locally. Reset keeps preferences; operating
  system backups are separate.
- `DepthworksGame.onLoad` starts progression/performance telemetry only in debug
  builds. Logs remain local and are exported only by user action.
- Version 1.1.0 removed Google Mobile Ads and UMP. There is no advertising,
  analytics, crash-reporting, account, or developer-hosted backend in the app.
  The policy still covers version 1.0.0 because old installs may contain them.
- No precise location, camera, microphone, contacts, or photo access is requested.
- The static support site has no third-party embeds or client-side trackers;
  GitHub Pages still processes technical hosting requests.

Primary references for updating these disclosures:

- [Google Play: user data and privacy policy requirements](https://support.google.com/googleplay/android-developer/answer/10144311)
- [Apple: App Review Guidelines, privacy](https://developer.apple.com/app-store/review/guidelines/#privacy)
- [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)
- [GitHub Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

