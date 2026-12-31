---
layout: default
title: Privacy Policy
---

This policy explains how Daydream handles your information when you explore cities, save destinations, use Google-powered maps and place details, or opt in to Email Forwarding.

## On your device

Daydream stores your Wishlist, trip plans, visited countries, and app preferences on your device. I don’t operate a Wishlist account or a server that receives your saved list. Opening a saved city still requests its place information from Google.

You can remove saved cities in Wishlist. Deleting the app removes its local app data. Apple device backups may include app data according to your backup settings; see [Apple’s iCloud Backup information](https://support.apple.com/en-us/108770).

On supported devices, Daydream generates city summaries using Apple’s on-device Foundation Models language model. Daydream does not send those prompts to an AI server operated by me.

## Optional iCloud sync

In versions that offer iCloud sync, you can turn it on in Profile. It’s off by default. If you enable it, Daydream uses Apple’s CloudKit service to sync your saved cities and place bookmarks, trip plans (including saved flight and booking details and notes), and visited countries (including years and notes). Apple stores this information in a private database tied to your iCloud account. iCloud sync by itself doesn’t require a separate Daydream account.

Turning off sync keeps your device copy and the data already stored in iCloud. If you clear a collection in Profile while sync is on, its deletion is synced the next time Daydream connects successfully. If you’ve used sync and clear data while sync is off, those deletions can sync when you turn it back on. Deleting the app removes its device copy and leaves the copy already stored in iCloud.

<a id="email-forwarding-invite-only-beta"></a>

## Email Forwarding (invite-only)

Email Forwarding is optional. You don’t need a forwarding account to create trips manually. If you opt in, Daydream uses an account identifier from Sign in with Apple to associate you with a dedicated forwarding address and inbox. Signing in does not give Daydream access to your mailbox or verify the sender of an email. Daydream does not request your name or contact email from Sign in with Apple for this feature. When automatic Apple authorization revocation is available, Daydream securely stores an encrypted Sign in with Apple refresh token solely to revoke Apple authorization when you delete your forwarding account. The token is deleted with the account.

[Resend](https://resend.com/security/gdpr/) receives the messages you choose to forward. Its copy can include sender and recipient addresses, the subject, message contents, and any included attachments. Resend retains received emails for 30 days under the plan Daydream uses; individual received emails cannot be deleted before that window ends.

Daydream’s backend, hosted on Cloudflare, reads eligible forwards to extract flight information, such as flight numbers, airports, dates and times. It stores parsed previews for up to seven days, not the original email, its sender, subject, attachments, or booking reference. Daydream keeps account-linked receipt and quota records for the current and previous UTC calendar months to run the inbox, prevent duplicate processing and enforce usage limits. Daydream saves imported flight details only after you review and confirm them. You can create a new trip; in version 5.16 or later, you can also add the flights to an eligible upcoming trip in the same city. Saved trips use the app’s existing iCloud sync, separate from the forwarding account.

If you enable notifications on a device, Daydream stores its Apple push token and uses Apple Push Notification service to send processing results. You can turn notifications off in iOS Settings. Daydream does not use forwarding data for advertising or tracking.

To remove the forwarding account, open **Email Forwarding → Settings → Delete forwarding account**. This turns off the forwarding address and removes Daydream’s forwarding inbox, account-linked receipts, active sessions and push registrations. It does not remove saved trips, copies in your own mailbox, or copies held by Resend until its retention window ends. Daydream attempts to revoke its Sign in with Apple authorization during account deletion. If automatic revocation is unavailable, you can [stop using Sign in with Apple for Daydream](https://support.apple.com/en-us/102571) in your Apple Account settings.

<a id="email-forwarding-beta-terms"></a>

### Email Forwarding Terms

- Forward only flight confirmations you’re authorized to share. Do not send passwords, payment card information, identity documents, or unrelated email.
- Keep your forwarding address private. Access is invite-only; availability and processing limits can change.
- Daydream may not recognize every itinerary. Check imported flight details against your airline confirmation before saving or relying on them. Importing flights changes only your trip in Daydream. It does not change your airline booking.

## Google Maps and Places

Daydream uses the Google Maps SDK and Google Places SDK to display maps, city photos, search suggestions, sights, eateries, and place information. Discovery cards request content when they load, including when you first open the app.

When you browse or search, Google receives the requests needed to provide those features. Depending on what you do, those requests can include search text, place identifiers, map areas, and the device coordinates described below. Google also processes SDK and network information, such as IP addresses and request metadata.

The Google SDK privacy manifests included in the current app declare these data types:

| Data type | Purpose | Linked to you or your device |
| --- | --- | --- |
| Device ID | Analytics and app functionality | Yes |
| Other data types | Analytics | Yes |
| Precise location | Analytics and app functionality | No |
| Coarse location | Analytics and app functionality | No |
| Search history | Analytics | No |
| Crash data | Analytics | No |
| Performance data | Analytics | No |
| Product interaction | Analytics | No |

These SDK declarations do not identify the data as used for tracking. Daydream does not show ads or add advertising tracking. Data linked to a device can still be linked to you even if you do not use Email Forwarding.

Google uses service data to operate, support, secure, and improve its products. Google’s [Maps Platform data collection and retention information](https://developers.google.com/maps/security/compliance/security-compliance) explains that requests are logged and that retention varies. I don’t set Google’s retention periods or control deletion of its service logs. Clearing app data does not delete information already received by Google.

When you use Google Maps features and content in Daydream, the [Google Maps End User Additional Terms of Service](https://maps.google.com/help/terms_maps/) and [Google Privacy Policy](https://policies.google.com/privacy) apply. You can also read [Google’s Maps SDK privacy disclosure guidance](https://developers.google.com/maps/documentation/ios-sdk/apple-privacy-policy) and [Places SDK privacy disclosure guidance](https://developers.google.com/maps/documentation/places/ios-sdk/apple-privacy-policy).

## Location is optional

With your permission, Daydream can use your location to find the city near you. When you use this feature, your device coordinates are sent to Google in a Nearby Search request. Depending on your iOS settings, the location can be precise or approximate.

Daydream requests location access while the app is in use. It does not request background location access, and I don’t operate a server that stores your location history.

You can change or revoke location access in iOS Settings under Privacy & Security → Location Services → Daydream. You can continue to explore cities with search or shuffle without granting location permission. Google’s privacy and retention practices apply to the location-related requests it receives.

## Support email

If you email [daydreamiosapp@gmail.com](mailto:daydreamiosapp@gmail.com), I receive your email address, your message, and any attachments you choose to send. I use that information to reply and help with your request. Email is also processed by the email providers involved in delivering it.

I keep support correspondence as needed to handle the request and any applicable recordkeeping obligations. You can contact me with questions about that correspondence or request its deletion, subject to those obligations.

## This website and external links

This website does not add analytics scripts, advertising, or tracking cookies. It is hosted on GitHub Pages. GitHub [logs visitor IP addresses for security](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages), and its [Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) applies to its hosting services.

Links to the App Store, Google Maps, reviews, or other websites may open services operated by other companies. Their privacy policies apply when you use those services.

## Your choices

- **Location:** change the app’s permission in iOS Settings, or use search and shuffle instead.
- **Saved travel data:** use Manage your data in Profile to clear Wishlist, Trips, or Countries. Use the iCloud sync switch in Profile to control syncing. Apple’s backup settings separately control whether app data is included in device backups.
- **Email Forwarding:** use the settings gear in Email Forwarding to manage or delete your forwarding account. Manage push permissions in iOS Settings.
- **Support information:** email me with a privacy question or a request concerning information you have sent me.

Daydream is a general-audience travel discovery app and is not designed specifically for children. If you have a concern about a child’s information, please contact me.

## Security and policy updates

I rely on iOS app storage protections and the services’ security measures, but no method of storage or transmission can be guaranteed completely secure.

I may update this policy as Daydream or its services change. The date at the top of this page shows when it was last updated. Daydream’s App Store privacy details are also available on its [App Store page](https://apps.apple.com/app/id1366747814).

## Contact

For privacy questions or requests, email [daydreamiosapp@gmail.com](mailto:daydreamiosapp@gmail.com).
