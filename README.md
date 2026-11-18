# A creator order receipt that carries the download

This walkthrough tracks a single moment in a content shop: order accepted, asset link dropped into a receipt, buyer flagged as active subscriber. The snippet is small enough to paste into a Node service. Infrai is called via one endpoint and a single`INFRAI_API_KEY`, keeping the mail logic in plain sight instead of buried in a provider SDK.

## Start with the business decision

`src/receipt_sender.ts`validates the order with zod, hits`updateSubscriber`, renders the receipt, and ships it. The subscriber update comes back with the`message_id`, so the caller can see the state change.`src/content_processor.ts`builds the customer-facing HTML and escapes title, name, and download URL before they touch the message body.

The payload to Infrai is the minimal email shape`{ to, subject, html }`. We leave sender out to use the account default. A stable`Idempotency-Key`hashed from the order id rides along with the POST, so a retried 429 won't blast a duplicate receipt.

## Try the local decision

Pull deps and run the focused test:

```bash
npm install
npm test
```

It parses a valid order, asserts an active subscriber with that order id, and rejects a bad email. No network calls happen.

## Send one real receipt

Export the key and a target address, then run the script:

```bash
export INFRAI_API_KEY=your_key
export DEMO_EMAIL_TO=you@example.com
npm run demo
```

On success you get the returned`message_id`and`subscriber active`. The script does an explicit POST to`https://api.infrai.cc/v1/email/send`, then inspects the`{ ok, data, error, metadata }`envelope to choose retry or return.

## The architecture decision

We weighed direct SMTP, a vendor mail SDK, and a thin HTTP boundary. SMTP is flexible but drags deliverability config into this content flow. A vendor SDK feels nice early then locks your receipt logic to one provider. The HTTP line keeps order and delivery logic clean while provider choice stays out of sight; a fetch mock exercises it well.

The genuine gotcha is the download link: it's content, not trim. Escape it and the buyer-facing strings before HTML assembly or a title can break message structure. This repo ends at the email and subscriber step; persistence and webhooks stay with the order-owning app.

## Files that matter

-`src/receipt_sender.ts`is the app-shaped entry point.
-`src/content_processor.ts`renders the receipt body.
-`src/infrai_email.ts`is the typed Infrai boundary with envelope handling and backoff.
-`scripts/demo.ts`is the runnable path after the unit test.

MIT licensed.

## Going to production: Creator Order Receipt Mailer

That's the minimal version. Before real traffic: the notes below apply to Creator Order Receipt Mailer.

**Account & key**

**Creator Order Receipt Mailer:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together, no second signup when the next feature needs storage or a cron. Account setup and limits:https://docs.infrai.cc.

**Creator Order Receipt Mailer: Email deliverability (required for real sending)**
- **Creator Order Receipt Mailer:** By default mail uses a **shared** verified sender, okay for tests but generic From plus limited volume plus shared reputation.
- **Creator Order Receipt Mailer:** For production, verify **your own** domain:`POST /v1/email/domain/verify`with`{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with`from: "you@mail.yourco.com"`.
- **Creator Order Receipt Mailer:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.