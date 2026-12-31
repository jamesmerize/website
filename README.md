# LittleScout Website (`littlescoutkids.com`)

Static, zero-cookie, zero-tracker HTML website built to match the LittleScout Android app (`com.littlescoutkids.app.mdwdhl`) with all pages needed for Google Play Store publishing.

## Included Files
- `index.html` — Landing page (8 learning worlds, 1,600 games, 66 themes, 16 offline tips, 4 stages, Free vs Full Family Pack)
- `privacy.html` — Privacy Policy (COPPA, GDPR-K & Google Play Families compliant)
- `terms.html` — Terms of Use & Google Play subscription disclosures
- `data-safety.html` — Data Safety transparency table & step-by-step deletion guide
- `support.html` — Parent Support & FAQ (Grown-Ups Gate, Restore Purchases, Offline TTS, Accessibility)
- `styles.css` — Shared Sunny Storybook stylesheet
- `assets/` — Scout mascot artwork (`scout-*.jpg`) and self-hosted local fonts (`fredoka.ttf`, `nunito.ttf`)
- `robots.txt` & `sitemap.xml` — Crawler setup

## Deploy to `littlescoutkids.com`
This folder requires **no build step**. Upload the contents of `website/` directly to any HTTPS host:
- **Cloudflare Pages** (recommended, free SSL): Connect repo or drag-and-drop `website/`, then add custom domain `littlescoutkids.com`.
- **Netlify** (free SSL): Drag-and-drop the `website/` folder on Netlify Drop, then connect `littlescoutkids.com`.
- **GitHub Pages** or **cPanel/shared hosting**: Upload contents of `website/` to the public web root (`public_html`).

## URLs to Paste Into Google Play Console
- **Website:** `https://littlescoutkids.com/`
- **Privacy Policy URL (mandatory):** `https://littlescoutkids.com/privacy.html`
- **Data Safety / Delete Data URL:** `https://littlescoutkids.com/data-safety.html`
- **Support Email:** `support@littlescoutkids.com` (set up email forwarding/mailbox with your domain registrar or host so Google Play reviewers and parents can reach you)
- **Terms of Use:** `https://littlescoutkids.com/terms.html`

## Important Before Submitting to Google Play
1. **Email mailbox:** Make sure `support@littlescoutkids.com` can actually receive emails before listing it on Play Console.
2. **Firebase App Check Data Safety check:** Because the current Android build includes Firebase AI Logic and Firebase App Check (reCAPTCHA Enterprise), `privacy.html` and `data-safety.html` transparently mention app-integrity/device signals. Review Google Play's Data Safety questionnaire accordingly (or, if you decide not to use Firebase in the final kids release, remove Firebase before submission and update that line in `privacy.html` / `data-safety.html`).
3. **Google Play link:** Once your app is published, verify the link in `index.html` (`https://play.google.com/store/apps/details?id=com.littlescoutkids.app.mdwdhl`) matches your final Play Store `applicationId`.
