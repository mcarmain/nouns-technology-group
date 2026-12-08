# Christmas card and sharing walkthrough

[Portfolio](../README.md) · [NTM8 product guide](../products/ntm8.md)

This walkthrough uses an example card and sample copy. It does not open checkout, process a photo, send email, or publish to Facebook. The standalone purchase flow described below has been implemented behind availability controls in merged application changes reviewed December 8, 2026. This walkthrough is not proof of live checkout or delivery. The existing [Christmas portrait gallery](https://ntm8.com/christmas) is separate.

## Make and buy one still card

| View | Example action | Expected result |
| --- | --- | --- |
| Verify email | Enter an email address or an email alias and follow the verification link. | Continue without creating an NTM8 member profile. |
| Design the card | Upload one photo and choose a Christmas look. | Review one still card before buying. |
| Review checkout | Check the card and the price displayed at checkout. | The purchase covers this still card only. There is no video generation or gallery unlock. |
| Receive the card | Open the delivery link sent to the verified email address. | Reopen the same purchased card later without purchasing it again. |
| View a received card | Open a card shared with you. | View the card and find the localized equivalent of **Make your own holiday card**. |

```text
┌──────────────────────────────────────┐
│            Happy Holidays            │
│           [ Sample photo ]           │
│            From your friend          │
│                                      │
│      Make your own holiday card      │
└──────────────────────────────────────┘
```

## Keep a published slideshow link working

An eligible existing Christmas campaign slideshow should continue to open at the **same published URL**. A replacement URL does not verify the original. A revoked share or removed asset stays unavailable.

A successful check opens the original link while signed out on desktop and mobile, plays the intended slides without cropping the subject, shows the complete caption, and follows the localized Christmas button to the creator. The original Christmas campaign URL was repaired in place. Both slides now have no automatic expiry. A desktop browser rendered the still, played the video, and showed the Christmas creator link. Signed-out requests verified both assets independently. No private share tokens are included here.

## Check localized Facebook previews

A localized campaign link has two distinct views: the preview that Facebook fetches and the page that opens when a visitor taps it. The preview title and description, the page caption, and the creator button should agree on the language. The trailer and creator destination should also match that choice. A language-neutral image can be reused if it contains no conflicting text.

| Example | What to check |
| --- | --- |
| Portuguese | Brazilian Portuguese preview metadata, Portuguese caption and trailer, and a button that opens the Portuguese creator. |
| Japanese | Japanese text in the preview and on the landing page, with the matching trailer and creator. |
| Arabic | Arabic preview text, matching media, and a right-to-left layout on the landing page. |

The same checks apply to every supported campaign language. A crawler response can verify titles, descriptions, locale tags and images supplied by NTM8. It does not verify Facebook’s cached rendering, what a group post looks like, or whether a post was published.

The live campaign served matching titles, descriptions, locale tags and preview images in all 23 languages on both NTM8 domains. The matching trailers played in a signed-out mobile-sized Chromium test. This is not confirmation of what Meta currently displays.

## Find the creator from YouTube

The [Christmas Short](https://www.youtube.com/shorts/QrPOFjxJryY) is a campaign preview, not a video product. Its public description directs viewers to [the channel profile](https://www.youtube.com/@NTM8Studio). The existing clickable profile link opens the holiday index. The proposed first profile link is [Create your holiday card](https://ntm8.com/christmas?utm_source=youtube&utm_medium=organic_social&utm_campaign=christmas_2026&utm_content=channel_profile); keep the general holiday link as a secondary option. Do not point viewers to standalone checkout until it is enabled and verified.

## Availability at a glance

| Journey | Status represented here |
| --- | --- |
| Christmas portrait gallery | Existing product; follow the live page for current access and pricing. |
| Standalone paid still card | Implemented behind availability controls; live purchase and delivery are not verified by this walkthrough. |
| Original published slideshow | Repaired in place; current media, button and no-expiry setting verified. |
| Localized campaign previews | Crawler metadata and mobile visitor playback verified; in-Facebook display not verified. |

Copyright © 2026 Nouns Technology Group LLC. All rights reserved.
