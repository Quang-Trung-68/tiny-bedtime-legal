# Bedtime Stories: Tiny Books — Legal

Public legal documents for the **Bedtime Stories: Tiny Books** mobile app (iOS + Android), by **APPX MEDIA**.

- [`privacy.html`](./privacy.html) — Privacy Policy
- [`terms.html`](./terms.html) — Terms & Conditions
- [`delete-account.html`](./delete-account.html) — Data Deletion
- [`index.html`](./index.html) — landing page linking all

## Hosting

These pages can be served for free via **GitHub Pages**:

1. Repo → Settings → Pages → Source: `main` branch, `/ (root)`.
2. URLs become:
   - `https://quang-trung-68.github.io/tiny-bedtime-legal/privacy.html`
   - `https://quang-trung-68.github.io/tiny-bedtime-legal/terms.html`
3. Put those URLs in the App (env `EXPO_PUBLIC_PRIVACY_URL` / `EXPO_PUBLIC_TERMS_URL`)
   and in App Store Connect (App Privacy + EULA fields).

> ⚠️ These documents describe the app's data practices for an **anonymous-only** model
> (no login/accounts; Firebase anonymous identifier; RevenueCat subscriptions; child name
> stored on-device only; no ads/tracking; no microphone). They are a starting point and
> should be **reviewed by qualified legal counsel** before publication.
