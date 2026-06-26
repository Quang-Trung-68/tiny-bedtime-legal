# Tiny Bedtime Stories — Legal

Public legal documents for the **Tiny Bedtime Stories** mobile app (iOS).

- [`privacy.html`](./privacy.html) — Privacy Policy
- [`terms.html`](./terms.html) — Terms of Use (EULA)
- [`delete-account.html`](./delete-account.html) — Account & Data Deletion
- [`index.html`](./index.html) — landing page linking all

## Hosting

These pages can be served for free via **GitHub Pages**:

1. Repo → Settings → Pages → Source: `main` branch, `/ (root)`.
2. URLs become:
   - `https://quang-trung-68.github.io/tiny-bedtime-legal/privacy.html`
   - `https://quang-trung-68.github.io/tiny-bedtime-legal/terms.html`
3. Put those URLs in the App (env `EXPO_PUBLIC_PRIVACY_URL` / `EXPO_PUBLIC_TERMS_URL`)
   and in App Store Connect (App Privacy + EULA fields).

> ⚠️ These documents are **templates** describing the app's actual data practices
> (Firebase anonymous auth, optional sign-in, RevenueCat subscriptions, child name stored
> on-device only, no ads/tracking). Replace every `[PLACEHOLDER]` (company name, contact
> email, jurisdiction) and have them **reviewed by qualified legal counsel** before use.
