# Cookie Policy

> **Canonical Live Page:** https://methe.tech/cookie-policy/  
> **Turkish Version:** [https://methe.tech/cerez-politikasi/](../../tr/legal/legal-cookie.md)  
> **MCP `doc_id`:** `legal-cookie` · **Collection:** `legal` · **Updated:** 2026-12-30

Cookie and browser-storage preferences remain under your control.

---

## The Short Version

This site may use cookies together with localStorage, sessionStorage, security mechanisms, and optional cookie-free analytics. Optional preferences and analytics only take effect if you give permission. **Accept all** enables both categories. In **Options**, you can continue with essential cookies only or choose which optional categories to allow. See the [Privacy Policy](https://methe.tech/privacy-policy) for the broader data picture.

## What Are Cookies?

Cookies are small text files stored on your device by your browser when you visit a website. They serve various purposes, from remembering your preferences to tracking your behavior across the internet. The key difference is intent. I use them only to make the Service work for you, not to profile you.

## Cookies & Storage I Actually Use

Here is a complete, transparent list of every cookie and storage mechanism active on this site. No hidden trackers, no surprises.

- Consent Record (localStorage): Remembers your choice for necessary, preferences/functional, and analytics categories. It is necessary for the consent mechanism itself.
- Preferences / Functional Storage: If you allow it, choices such as language and theme may be remembered in localStorage. Explicitly requested functions such as a guest cart may store their own functional data on your device.
- Authentication Token (auth\_token): A secure, HttpOnly cookie that maintains your login session if you create an account. It expires after 7 days. It cannot be accessed by client-side JavaScript, which is a deliberate security measure.
- Product and Security Storage: Academic-application drafts, GDP Cloud address cache, and functional data used by the MCP OAuth flow may be stored in localStorage or sessionStorage when you explicitly use those features.
- Service Worker Cache (PWA): The Progressive Web App caches static assets (CSS, JS, images) locally for faster loading and offline capability. No personal data is ever cached. This is technically browser storage, not a cookie.
- Cloudflare Security (\_\_cf\_bm): Cloudflare may set a short-lived cookie to distinguish humans from bots and protect the site from automated attacks. This cookie is strictly functional and contains no personal data.

## What I Don't Use

This list is longer than the one above, and I'm proud of that.

- No advertising cookies or ad network pixels. I do not place ads on this site. There are no advertising cookies, retargeting scripts, or ad network beacons here. Your visit will never follow you around the internet as a targeted ad.
- No Google Analytics or any user-tracking analytics. I do not use Google Analytics, Hotjar, Mixpanel, or any analytics service that tracks individual users, records sessions, or builds behavioral profiles. If I can't measure it without invading your privacy, I don't measure it.
- No Facebook Pixel, Meta tracking, or social media tracking cookies. There are no social media SDKs, share-tracking pixels, or embedded widgets that report your visit back to Meta, X, or any other social platform.
- No cross-site tracking of any kind. Nothing on this site communicates with third-party tracking networks. Your activity here stays here.
- No fingerprinting techniques. I do not use canvas fingerprinting, WebGL fingerprinting, audio context fingerprinting, or any other technique designed to uniquely identify your device without explicit consent.
- No third-party analytics that track individual users. Cloudflare Web Analytics is the only analytics tool in use, and it is entirely cookie-free. It provides aggregated traffic data only. I can see how many people visit, not who visits.
- No retargeting or remarketing cookies. You will never see a "follow-up" ad based on something you viewed on this site. I do not participate in any remarketing network or audience-building platform.

## But What About Analytics?

Cloudflare Web Analytics and optional download telemetry are cookie-free and load only after you allow the Analytics category. Rejecting analytics does not block the site's essential functions.

Separately, article and guide view counters operate as first-party, cookieless aggregate counters without writing cookies or localStorage to your device. Daily duplicate suppression uses an irreversible, server-keyed daily hash (HMAC-SHA256) so raw IP addresses are never stored and visits cannot be linked across days. A local visitor token (`mtt_vid`) is created only if you explicitly click **Like** or **Helpful** while signed out.

## Data Minimalism by Design

The philosophy extends beyond cookies. The entire platform is built on the principle that the best data to protect is data you never collected in the first place. For the full picture, see the [Privacy Policy](https://methe.tech/privacy-policy).

- Account creation requires only an email and password. Your name? Optional.
- No mandatory profile completion. Use the Service with the minimum information you're comfortable sharing.
- Cloudflare Turnstile protects forms without traditional CAPTCHAs and without tracking you.

## Managing Your Cookies

In **Options**, you can accept all categories, keep only essential cookies, or save your own selections. To change your choice later, open **Privacy preferences** in the site footer. You can also delete browser storage through your browser settings.

- Most browsers allow you to view, manage, and delete cookies in Settings > Privacy or Settings > Cookies.
- Clearing browser cookies or site storage may sign you out and remove device-saved preferences, drafts or guest cart data. This does not delete server-side account data. Manage optional categories through Privacy preferences in the site footer.
- You can also use browser extensions or privacy tools to block specific cookies if you prefer.

## Changes to This Policy

If I ever change the way cookies are used, which would only happen to further reduce them, I will update this page and reflect the change in the "Last Updated" date.

## Contact

If you have any questions about cookies or data practices, please reach out.

<ul>
<li>Email: dev@methe.tech</li>
<li>Website: https://methe.tech/contact</li>
</ul>

<aside class="legal-closing"><p>The best cookie policy is the one with almost nothing in it.</p></aside>
