# Google Ads — Enhanced Conversions decision

## Current conversion setup
- Google tag: `AW-18149758950` (gtag.js), loaded in `index.html`.
- Conversion action: `AW-18149758950/AEqLCMa2m7AcEOavvc5D`.
- Trigger: fires `gtag('event', 'conversion', …)` on every click of a WhatsApp
  (`wa.me`) link. See the conversion script in `index.html`.

## Why "Enhanced Conversions needs attention" appeared
Enhanced Conversions (EC) for web works by sending **hashed first-party customer data**
(email, phone, name, address) alongside the conversion, via an in-page
`gtag('set', 'user_data', { … })` call. Google Ads flagged the action as
"needs attention" because EC is enabled on it but the page sends **no** `user_data`.

## Why we are NOT implementing the in-page code
This site is a single static page with a **WhatsApp-click funnel**:
- There are no forms and no signup/checkout/contact fields — the page collects
  no email, name, or address.
- The `wa.me` links point to the **business** number (`6596749304`), so the
  visitor's own phone number is never available to the page.

There is therefore no first-party data to feed into `user_data`. Adding an empty or
placeholder `gtag('set', 'user_data', …)` call would not satisfy EC and would clear
nothing — it would just be dead code. EC genuinely does not fit this funnel.

## Decision
**Turn Enhanced Conversions OFF** for this conversion action in Google Ads, rather than
modifying the site. Disabling EC does not affect existing conversion data; standard
WhatsApp-click conversion tracking continues to work unchanged.

### How to turn it off (Google Ads UI)
1. **Tools / Goals → Conversions → Summary**.
2. Open the WhatsApp-click conversion action (`AW-18149758950/AEqLCMa2m7AcEOavvc5D`).
3. **Settings →** expand **Enhanced conversions**.
4. Uncheck **Enable enhanced conversions → Save**.

> Note: From June 2026 Google is collapsing EC for web/leads into a single account-level
> switch. You can still opt this conversion action out at the conversion-action level.

## When to revisit
If the site ever adds an email capture or booking form, wire its email/phone into
`gtag('set', 'user_data', { email: <value> })` **before** the conversion event fires,
then re-enable Enhanced Conversions on the conversion action.

## References
- About the EC for web tag diagnostics report — https://support.google.com/google-ads/answer/11956168
- Set up EC for web using the Google tag — https://support.google.com/google-ads/answer/13258081
- Updates to EC settings (June 2026 single switch) — https://support.google.com/google-ads/answer/16884284
