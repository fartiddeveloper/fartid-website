# FartAI website — 1.1.8 update

Static website for the existing GitHub Pages repository `fartiddeveloper/fartid-website`. English, responsive design, no external scripts, fonts or trackers. This package is independent of the Android project.

## Preview and publish

1. Extract the ZIP to a new folder. Open `index.html` in a browser. Check the home page and the Parents, Privacy and Terms navigation on desktop and phone.
2. Save a copy of the current website (GitHub repository → Code → Download ZIP).
3. The eligible publisher must review and approve the privacy/terms text and family-controls information before deployment. Confirm publisher legal identity, contact email, trader disclosures where applicable, actual support retention practices and applicable privacy rights. Confirm the date of the policy update; revise the dates if necessary. Validate the adult enrollment mechanism and inspect the actual signed release, including merged permissions, data practices and SDKs. The current website copy distinguishes older test versions from the 1.1.8 open beta candidate; do not imply that protections already exist in older versions.
4. Open https://github.com/fartiddeveloper/fartid-website on the existing repository. Select the publishing branch (currently `main`), then Add file → Upload files. Upload the contents of the extracted folder, not the ZIP and not an extra enclosing directory. Keep the `assets` folder structure. Commit with message `Update website for FartAI 1.1.8 open beta`. Leave existing `pulse.svg` in place if present. No need to create a new repository or change the Pages settings.
5. After GitHub Pages completes deployment, verify these URLs in a logged-out browser:
   - https://fartiddeveloper.github.io/fartid-website/index.html
   - https://fartiddeveloper.github.io/fartid-website/privacy.html
   - https://fartiddeveloper.github.io/fartid-website/terms.html
   - https://fartiddeveloper.github.io/fartid-website/parents.html
6. The privacy policy URL already used by the app stays the same. Check the Play Console entry. Do not upload or change the Android closed-test release merely to update the website. Update release status and add the confirmed public store link only when publicly available.

## Contents

- `index.html` — landing page with actual brand mascot, feature overview, illustrative Fartprint and Fartster personalities.
- `parents.html` — plain-language guide for families, including sharing authorization and private backups.
- `privacy.html` — revised privacy notice; the existing URL is preserved.
- `terms.html` — revised terms; the existing URL is preserved.
- `style.css` — shared responsive styling.
- `assets/` — two existing brand PNGs retained unchanged from the supplied website archive. Confirm rights for public distribution.

## Verification and limitations

Checked against the supplied 1.1.8 source, including relevant sections of `MainActivity.kt`, `ParentSharing.kt`, `SharingPolicy.kt`, `SafeCardArt.kt`, the main Android manifest, Gradle configuration and privacy/export documentation. See WEBSITE_REVIEW.md for the checks performed on this revision. The Fartprint example is an illustration, not a screenshot or real recording. No personal collection screenshots or recordings are included. No live website files or Android source have been modified.

This website is a proposed publication update, not proof of Google Play compliance or legal approval. The eligible publisher should review Google Play's Families and User Data policies and verify the actual implementation, before launch. The app’s adult enrollment mechanism remains a release gate. A password set by a device user is not independently verified adult authorization.
