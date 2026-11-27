# FartID website deployment

Upload the contents of this folder (not the ZIP) to a new public GitHub repository named `fartid-website`. In Settings → Pages select Deploy from a branch, main, /(root), then Save. The actual published address will appear in Pages settings. Open the home page and privacy.html without logging in and verify HTTPS.

Before publishing, the adult publisher must confirm the publisher identity, effective date (27 November 2026 if published today), support email, and policy accuracy for the final signed app and actual support retention practices. Update the date if publication occurs later.

Once the URL works, place the full privacy.html URL in app/src/main/res/values/fartid_privacy.xml, in fartid_privacy_policy_url. Do not copy website files into the Android project. Do not upload Android source, recordings, keys or passwords to this public repository. Add the same URL to Google Play. Preserve the tested optimization setting and remove temporary debug signing before production signing.


Terms update: publisher must review terms.html, verify legal identity and public trader contact details, and adjust effective date if needed. Upload terms.html and optionally replace index.html and privacy.html to add navigation links (merge instead if locally modified). Existing privacy text and artwork are unchanged. Verify public URL before entering in Play Console.
