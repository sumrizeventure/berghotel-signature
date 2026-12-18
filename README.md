# Berghotel Eisenach – Google review signature

Hosts the images for the Google review card used in the email signature of the
Berghotel Eisenach. The card links to the hotel's Google review page. Below it, a
quiet grey line ("Etwas hat nicht gepasst? Schreiben Sie uns hier.") opens an email
to info@berghotel-eisenach.de; only the word "hier" is a link.

| File | Purpose |
| --- | --- |
| `berghotel-review-widget.html` | The signature card. Open it in Chrome, press Ctrl+A, Ctrl+C and paste it into Gmail's signature editor. |
| `assd.txt` | The same card as plain HTML code, for pasting into an HTML email (e.g. in ASSD). |
| `berghotel-logo.png` | Hotel logo on a white rounded tile (shown at 160×136 px). |
| `google-g.png` | Google "G" badge (shown at 30×30 px, stored at 3×). |

The images are served with GitHub Pages:

- https://sumrizeventure.github.io/berghotel-signature/berghotel-logo.png
- https://sumrizeventure.github.io/berghotel-signature/google-g.png

**Keep this repository public and keep the file names.** Emails that have already
been sent load the images from these addresses. To swap an image, upload a
replacement with the same name and size.

## GoHighLevel (automatic emails)

GHL's workflow email editor rewrites normal card code (links turn blue and underlined, the
button disappears). `ghl-code.txt` is the card as images with links, which GHL keeps:
open the workflow's Send Email action, switch the editor to source code, and paste the
content of `ghl-code.txt` where the card should appear.

| File | Purpose |
| --- | --- |
| `ghl-code.txt` | Paste-ready code for GHL: card image (links to the review page) + feedback line image (opens the email). |
| `berghotel-card-image.png` | The card as one image (340 px wide, stored at 3×). |
| `berghotel-feedback-image.png` | The grey feedback line as an image. |

## Premium variant

`berghotel-premium-review-widget.html` is the same card in the premium style: the logo sits on a
black "card face" image (`berghotel-card-face.png`, graphite with a soft shadow, no chip, so it
does not look like a payment card), the card has 18px corners and no divider. Install it like
the normal card. `ghl-code-premium.txt` is its image version for GoHighLevel
(`berghotel-premium-card-image.png`, `berghotel-premium-feedback-image.png`).

## Premium: Twin design (Dec 2026)

`berghotel-premium-review-widget.html`: Twin design (face `berghotel-card-face-v2.png`, button image `berghotel-cta-v1.png`, shorter text). `berghotel-premium-light-review-widget.html`: light champagne version (face `berghotel-card-face-light-v1.png`, button `berghotel-cta-light-v1.png`).
The CTA button is an image, a twin of the card face (same width and corners), so dark mode in
the Gmail app cannot make it unreadable. Earlier premium images stay online for emails already
sent. `ghl-code-premium.txt` still shows the earlier premium design.

### White version

`berghotel-premium-white-review-widget.html`: white Twin card (face `berghotel-card-face-white-v1.png`, logo in warm dark ink; black Twin button `berghotel-cta-v1.png`; the earlier white button `berghotel-cta-white-v1.png` stays online). All Berghotel premium cards now use Arial for the headline, like the other cards.
