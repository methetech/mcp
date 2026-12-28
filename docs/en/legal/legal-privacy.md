# Privacy Policy

> **Canonical Live Page:** https://methe.tech/privacy-policy/  
> **Turkish Version:** [https://methe.tech/gizlilik-politikasi/](../../tr/legal/legal-privacy.md)  
> **MCP `doc_id`:** `legal-privacy` · **Collection:** `legal` · **Updated:** 2026-12-28

Your data is not a commodity. It is a responsibility I take seriously.

---

## My Commitment to Your Privacy

Me the Tech operates the website methe.tech (the "Service"). This Privacy Policy explains how I collect, use, disclose, and safeguard your information when you visit the Service. By using the Service, you also agree to the [Terms of Service](https://methe.tech/terms).

I believe that privacy is a fundamental right, not a negotiable feature. I collect only what I need, I store only what I must, and I never sell your data to anyone. Period.

## Information I Collect

I collect information that you voluntarily provide and information that is automatically collected when you use the Service.

- Account Information: When you create an account, I collect your email address and a securely hashed password. Your name is optional and only collected if you choose to provide it. If you sign in with Google, I receive your name, email, and profile picture from Google's OAuth service.
- Contact Form Data: When you reach out through the contact form, I collect your name, email, and message content.
- GDP Cloud Billing Information: When you start or manage a paid GDP Cloud subscription, I store the selected plan, billing interval, subscription status, provider identifiers, entitlement period, and metered usage. Full payment-card details are entered directly with the payment provider and are not stored on Me the Tech servers.
- Usage Analytics: I use Cloudflare Web Analytics for aggregate traffic measurement. Its analytics script is loaded only after you explicitly allow the Analytics category.
- Technical Data: The servers automatically log standard technical information including IP addresses (anonymized), browser type, operating system, and referring URLs. This data is used exclusively for security monitoring and service optimization.

## Cookies & Local Storage

Cookies, localStorage, and where needed sessionStorage are used for necessary session/security functions, features you explicitly request, and — only when you allow them — preference persistence and aggregate analytics. Optional categories are off on a first visit. See the [Cookie Policy](https://methe.tech/cookie-policy) for the full breakdown.

- Authentication Cookie (auth\_token): A secure, HttpOnly cookie that maintains your login session. It expires after 7 days and cannot be accessed by client-side JavaScript.
- Consent Record: The methe\_cookie\_consent\_v1 key is stored in localStorage so your choice for the optional Preferences and Analytics categories can be enforced.
- Preference Storage: When you allow Preferences, theme, language, and an optional academic-application draft may be stored in localStorage; revoking Preferences clears those optional records.
- Requested-Function Storage: Features you explicitly initiate — such as the guest cart, GDP pricing/checkout-address flows, and MCP authorization — may use relevant browser storage so the requested flow can continue.
- Service Worker Cache: The Progressive Web App (PWA) caches static assets locally for faster loading and offline capability. No personal data is cached.
- I do not use advertising cookies, advertising pixels, or third-party ad-tracking cookies. Cloudflare Web Analytics is used for cookie-free aggregate measurement only after Analytics consent.

## How I Use Your Information

Your information is used strictly for the purposes you provided it for.

- To provide, maintain, and improve the Service
- To create and manage your account
- To send you account verification, password reset, and service-related communications via email (Cloudflare Email Sending)
- To respond to your inquiries submitted through the contact form
- To create, administer, reconcile, and support GDP Cloud subscriptions and entitlements
- To measure GDP Cloud gateway usage, enforce plan limits, and prevent billing abuse
- To detect, prevent, and address security threats and abuse
- To comply with legal obligations

## Third-Party Services

I integrate with a limited number of trusted third-party services, each chosen for their privacy practices and reliability.

- Cloudflare: Provides the CDN, DDoS protection, DNS, and optional aggregate analytics. Cloudflare processes requests to deliver content securely; the Web Analytics browser script is loaded only after Analytics consent.
- Google OAuth: Used for optional Google Sign-In. I receive only your name, email, and profile picture. I do not access your Google contacts, calendar, or any other Google service data through your login.
- Cloudflare Email Sending: Delivers transactional emails such as password resets and email verification; processes recipient addresses and the message data required for delivery. Google Workspace handles business mailbox correspondence and related email data. The previous Brevo service is no longer used for new methe.tech application emails; historical records may remain subject to applicable retention obligations.
- Lemon Squeezy: Processes GDP Cloud checkout, recurring subscription payments, invoices, payment-method management, and cancellation through its hosted checkout and customer portal. It receives the billing and transaction information needed to provide those services under its own terms and privacy policy.
- Creem: May be used for hosted GDP Cloud checkout and subscription processing when the channel is enabled and configured. The billing and transaction information needed for these operations is processed under the provider's own terms and privacy policy.
- Cloudflare Turnstile: A privacy-preserving CAPTCHA alternative used to protect forms from automated abuse. Unlike traditional CAPTCHAs, it does not track users.

## Google API Services User Data Policy

Me the Tech's use and transfer to any other app of information received from Google APIs will adhere to the Google API Services User Data Policy, including the Limited Use requirements. Specifically regarding Google OAuth data:

- Data Accessed: When you sign in with Google, I request access to your primary email address, your name, and your profile picture. I do not request access to your Google contacts, drive, calendar events, or any other private Google data.
- Data Usage: The accessed data (email, name, profile picture) is strictly used to create your account and identify you within the system.
- Data Sharing: I do not share, sell, or transfer your Google user data to any third parties for advertising, marketing, or any other purpose.
- Data Storage & Protection: Your Google account data is stored in a secure database protected by industry-standard encryption (TLS 1.3 in transit, encrypted at rest) and strict access controls via Cloudflare's security infrastructure.
- Data Retention & Deletion: Your Google user data is retained only as long as your account remains active. You may request the deletion of your account and all associated data at any time by contacting me, and I will securely purge it within 30 days.

## GDP / MCP Gateway Data Flow

The [GDP execution MCP endpoint](https://mcp.methe.tech/gdp/mcp) supports relay between an authorized AI host and connected GDP Desktop or Node runtime, plus account-scoped continuity features. The [public knowledge MCP](https://mcp.methe.tech/) is a separate read-only documentation surface and grants no device authority. GDP is not a source-code hosting service.

- When you use a GDP tool, the data required to complete that call may pass through the gateway. This may include metadata about repositories open in GDP, selected file contents, diff or context output, Patch Doctor reports, patch text, and queue status information.
- Transient tool-call arguments and results are scrubbed during the dispatch and delivery lifecycle; completed or expired call records are eligible for automatic cleanup. Delivery or expiry does not imply immediate physical deletion of every record.
- Account-scoped Lane, Task, checkpoint, Agora, Chronicle and Wire continuity records explicitly saved for collaboration are distinct from transient relay payloads. Optional synchronization, diagnostic, security and billing records have separate retention scopes. Do not add secrets or unnecessary personal data to these records.
- Repository-changing actions remain subject to the connected authorized runtime's local policy and user approval where required. The public knowledge MCP does not perform those actions.
- GDP is local-first, but the hosted gateway is not zero-knowledge while a request is in flight. If an AI host calls GDP tools, selected repository context may pass through both the AI host and the gateway. Do not connect repositories or request file context that you do not want to pass through that flow.
- You must not use GDP / MCP Gateway to develop, transmit, or facilitate unlawful, harmful, abusive, or rights-infringing content or activity. You are responsible for the data you select, the instructions you provide, the patch proposals you generate, and any local actions you take in GDP Desktop. I fulfill the gateway's temporary processing and automatic deletion responsibilities, but you remain responsible for your use of the tools and the results of that use.

## GDP Browser Companion

GDP Browser Companion is a Chrome extension that connects your visible conversations on ChatGPT, Gemini, and Claude with Git Diff Patcher Desktop running on the same computer. It communicates with GDP Desktop through an authenticated loopback relay at 127.0.0.1 and does not require a separate privacy-policy URL.

- Supported sites and single purpose: The extension operates only on chatgpt.com, gemini.google.com, claude.ai, and the authenticated GDP Desktop relay at 127.0.0.1. It does not access unrelated websites or monitor your general browsing activity.
- Data processed: To perform user-requested handoffs, the extension may process visible conversation text, composer content, AI responses, supported page and conversation URLs, repository context and local tool results selected through GDP, repository and conversation bindings, and local workflow identifiers.
- Authentication information: The extension stores a localhost relay access token used only to authenticate communication with GDP Desktop. It does not collect your AI-account passwords, session cookies, or other provider credentials.
- Local storage and retention: Extension preferences, relay settings, repository and conversation bindings, and processed handoff identifiers may be stored locally through Chrome extension storage. They remain on your device until you clear the extension's local data or remove the extension.
- AI-provider transfer: When you choose to prepare or send a prompt, conversation content and selected repository context may be submitted to the AI service you selected through its visible website. ChatGPT, Gemini, and Claude process that information under their own terms and privacy policies. The extension's loopback relay traffic is not sent to Me the Tech servers. If you separately use the hosted GDP / MCP Gateway, the gateway section above applies to that flow.
- Data not collected: The extension does not collect payment information, precise location, advertising identifiers, mouse movement, scroll history, keystroke logs, or browsing activity outside the supported AI websites. It does not load or execute remote JavaScript or WebAssembly.
- User control: You control which conversation and repository are connected, what repository context is exposed, whether native web auto-send is enabled, and when locally stored extension data is cleared. Native web auto-send is disabled by default.
- Restricted use: Browser Companion data is not sold, used for advertising, used for unrelated profiling, transferred for purposes unrelated to the extension's single purpose, or used to determine creditworthiness or for lending.

## Data Security

I implement industry-standard security measures to protect your data.

- All data in transit is encrypted via TLS 1.3 (HTTPS enforced via HSTS with a 1-year max-age)
- Passwords are cryptographically hashed using bcrypt before storage. I never store plaintext passwords
- Authentication tokens are signed with HS256 (HMAC-SHA256) and transmitted only via secure, HttpOnly cookies
- The Content Security Policy (CSP) strictly limits which domains can serve scripts, styles, and other resources to the site
- Session tokens are stored as SHA-256 hashes in the database, ensuring even database access cannot compromise active sessions
- The infrastructure runs on Cloudflare's edge network with built-in DDoS protection and Web Application Firewall (WAF)

## Data Retention

I retain your data only as long as necessary for the purposes described in this policy.

- Account data is retained while your account is active. You may request deletion at any time.
- Contact form submissions are retained for 1 year.
- GDP Cloud subscription, entitlement, invoice-reference, and usage records are retained while needed to provide the subscription, reconcile payments, resolve disputes, prevent abuse, and meet legal or accounting obligations.
- Server logs are automatically rotated and deleted after 30 days.
- Transient GDP tool-call payloads are scrubbed according to the call lifecycle and call records are eligible for automatic cleanup. Explicitly saved account continuity, security and billing records have separate retention scopes.
- Authentication sessions expire after 7 days and expired session records are periodically purged.

## Your Rights

Regardless of where you are located, I respect and uphold the following rights for all users.

- Right to Access: You can request a copy of all personal data I hold about you.
- Right to Rectification: You can update or correct your personal information through your profile settings or by contacting me.
- Right to Deletion: You can request complete deletion of your account and associated data. I will process this within 30 days.
- Right to Data Portability: You can request your data in a structured, machine-readable format.
- Right to Withdraw Consent: Where processing is based on consent, you may withdraw it at any time without affecting the lawfulness of prior processing.
- Right to Object: You can object to processing of your personal data for specific purposes.

## Children's Privacy

The Service is not directed to individuals under the age of 16. I do not knowingly collect personal information from children. If I become aware that I have collected data from a child without parental consent, I will take immediate steps to delete that information.

## Changes to This Policy

I may update this Privacy Policy to reflect changes in practices, technology, or legal requirements. For material changes I will update the Last Updated date; if a change affects the scope of existing consent, I may also request a new preference choice.

## Contact

If you have any questions, concerns, or requests regarding this Privacy Policy or data practices, please reach out.

<ul>
<li>Email: dev@methe.tech</li>
<li>Website: https://methe.tech/contact</li>
</ul>

<aside class="legal-closing"><p>Your trust is the foundation of everything I build.</p></aside>
