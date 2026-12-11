---
name: createpay-onboarding
description: Build, fix or extend the CreatePay customer onboarding widget in Zoho Creator, covering Zoho Sign embedded signing and the Worldpay Hosted Payment Pages card step. Use for any task about Creator widgets, Zoho Sign inside a frame, Deluge signing functions, saving a card token with Worldpay, or errors such as a blank signing frame or X-Frame DENY.
---

# CreatePay onboarding widget

Flow: sign the agreement (Zoho Sign), save a card for £0.00 (Worldpay), then confirmation.

## Files
- `assets/widget.html`: the full widget. Edit this rather than starting again, and keep the branding and `CONFIG` block.
- `assets/get_sign_url.dg`: Deluge behind the Custom API `get_sign_url`.
- `assets/signed.html`: optional redirect page after signing.
- Read `references/zoho-sign.md` before changing signing, and `references/worldpay.md` before changing the card step.

## Rules (and why)
- Secrets and OAuth stay in Deluge connections. Anything in the widget is visible to the customer.
- The browser sends only a random `ref`. Look up request and action IDs on the server, so nobody can ask for another person's document.
- Treat browser messages and callbacks as hints. Confirm signature and token status server-side before showing success.
- Use Creator widget SDK v2: `https://static.zohocdn.com/creator/widgets/version/2.0/widgetsdk-min.js`. No `ZOHO.CREATOR.init()`.
- Do not claim something works until it has run inside Creator. The SDK does not work properly on localhost.

## Current state
- Signing is written but untested in Creator.
- `paymentEndpoint` and `tokenEndpoint` are placeholders. The server side of the card step is not built.
- `demo: true` previews with fake data; `false` uses real services.
- Replace the `0000 000 0000` phone numbers.

## Build and deploy
`zet init` (Creator), copy `widget.html` into `app/`, `zet pack`, upload the zip, add the widget to a page and pass `ref`.
