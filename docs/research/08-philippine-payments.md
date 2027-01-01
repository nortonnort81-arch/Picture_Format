# Philippine payments: selling Premium in PHP (web v1, Play v2)

Researched 2027-01-02 from primary sources (provider docs, pricing pages, Google Play help, Philippine law). Claims marked **unverified** could not be confirmed on an official page. Fees change often: check the live page before pricing.

Context: web app first (Next.js + Supabase), Premium monthly/yearly in PHP, free trial of 7 days or 30 pages starting on the first scan with no card; v2 Android app via Capacitor must use Google Play Billing for the same Premium.

## 1. Stripe

- **A Philippine business cannot open a Stripe account.** The Philippines is not on Stripe's supported-countries list; the Asia-Pacific countries listed are AU, HK, IN (preview), ID (preview), JP, MY, NZ, SG, TH. <https://stripe.com/global>
- **PHP is a Stripe presentment currency** (minimum charge 0.50 PHP), so an account in a supported country can charge Filipino cards in PHP and settle in its own currency. <https://docs.stripe.com/currencies>
- **Workaround: a foreign entity.** Stripe Atlas forms a Delaware C-corp or LLC for founders "from anywhere in the world" for $500 (includes first-year registered agent), then $100/year for the agent, plus Delaware franchise tax/annual fees and US federal/state tax filings that Atlas does not do for you. <https://stripe.com/atlas>
- **Catches:**
  - Ongoing US compliance cost and tax filings for a product whose customers are all in the Philippines (above).
  - Payouts are in the foreign entity's currency, converted from PHP (<https://docs.stripe.com/currencies>); getting money to the Philippine founders is a separate step.
  - A nonresident seller of digital services to Philippine consumers must itself register for and remit 12% PH VAT (see §4).
  - **Unverified:** Stripe supporting GCash, Maya or other PH e-wallets. Nothing found on official pages; assume cards only.
- Stripe's free-trial features (trial offers, `missing_payment_method` end behaviour) are documented at <https://docs.stripe.com/billing/subscriptions/trials>. They don't matter here: our trial is "7 days **or** 30 pages, from first scan", which no provider models, so the trial lives in our own database (see §5).

## 2. Local providers and merchants of record

| | PayMongo | Xendit (PH) | Maya Business | Dragonpay | Paddle (MoR) | Lemon Squeezy (MoR) |
|---|---|---|---|---|---|---|
| Subscriptions API | Yes: Plans + Subscriptions, auto-collected invoices | Yes: Recurring Plans / cycles | Yes: Vault subscriptions | "Recurring Payments" product listed; API not found | Yes | Yes |
| Auto-charge methods | Visa/Mastercard cards and Maya | Cards (save + merchant-initiated ✓); Maya (save + recurring ✓); GCash only via `GCASH_LINK_AND_PAY`, needs partner activation, tables contradict | Cards only (page mentions no wallet) | Unverified | Cards (PH buyers priced in USD) | n/a (shutting down) |
| PHP | PHP only | PHP and USD for cards | PHP | PHP | **No** PHP pricing: PH buyers see USD | Not mentioned |
| Intervals | weekly / monthly / yearly | daily / monthly / yearly | DAY / MONTH / YEAR × count | Unverified | Yes | — |
| Free-trial field | None documented | None documented | `startDate` only | — | Yes (not checked in detail) | — |
| Webhooks | `subscription.*`, `subscription.invoice.*` | `recurring.cycle.*`, `recurring_plan.*`, `payment_token.*` | None documented on subscription page | Postback (not checked) | Yes | — |
| Fees | see below | see below | Unverified | Unverified | 5% + 50¢ | 5% + 50¢ |

### PayMongo

- Subscriptions: "PayMongo generates invoices and collects payment on each cycle automatically"; supported methods Visa/Mastercard and Maya; on-demand plans (you trigger each charge) support Maya only; failed payments retried daily up to 3 times; **must contact support to enable subscriptions before going live**. <https://docs.paymongo.com/docs/payment-acceptance-subscriptions.md>
- Plan: currency PHP only; interval weekly/monthly/yearly; `interval_count` 1–10; minimum amount 2000 (₱20.00); no trial fields. <https://docs.paymongo.com/reference/plan-resource.md>
- Webhooks: `subscription.activated`, `.past_due`, `.unpaid`, `.updated`; `subscription.invoice.created`, `.finalized`, `.paid`, `.payment_failed`, `.updated`. <https://docs.paymongo.com/docs/developer-tools-webhooks-events.md>
- Fees (VAT-exclusive): local cards 3.125% + ₱13.39; international cards 4.02% + ₱13.39; GCash 2.23%; Maya 1.79%; GrabPay 1.96%; QR Ph 1.34%. <https://www.paymongo.com/pricing>
- Also has a test-mode endpoint to trigger a new subscription cycle, and a full docs index for agents. <https://docs.paymongo.com/llms.txt>
- **GCash is not a subscription method.** A GCash user would pay each period by hand (e.g. a Checkout Session for one period, then our server extends access).

### Xendit

- Subscriptions: schedule with `anchor_date` + interval (daily/monthly/yearly), retry configuration, several payment tokens tried in priority order, webhooks `recurring.cycle.created/retrying/succeeded/failed`, `recurring_plan.activated/inactivated`. No trial feature mentioned. <https://docs.xendit.co/docs/subscriptions-overview.md>
- PH cards: PHP and USD; Save ✓; Merchant Initiated Transaction ✓; token valid until card expiry. <https://docs.xendit.co/docs/cards-8.md>
- Maya: Save ✓, Recurring ✓, compatible with Subscriptions. <https://docs.xendit.co/docs/maya.md>
- GCash: `GCASH` is one-time; `GCASH_LINK_AND_PAY` is for recurring but needs "additional activation process with partner", and the same page's feature table marks Save / MIT as unsupported. **Treat GCash recurring as unverified.** <https://docs.xendit.co/docs/gcash.md>
- Fees: **unverified.** The pricing page returned 403 to our fetcher; search snippets of <https://www.xendit.co/en-ph/pricing/> show roughly cards 3.5% (domestic) / 4.5% (international), GCash ~3.2%, Maya 2.0%, each plus a ₱11 processing fee.

### Maya Business

- Vault subscriptions: card is tokenized and verified (e.g. ₱10 test charge, refunded), then a subscription with `interval` DAY/MONTH/YEAR and `intervalCount`; "Vault will attempt to charge payments every 11:00pm (GMT+8)"; a failed payment makes the subscription **inactive** (no retry described); no webhooks or trial described; cards only. <https://developers.maya.ph/docs/subscription-using-maya-vault>
- Other Maya pages say Vault is "secure card storage only" and your system schedules charges, which contradicts the above. <https://developers.maya.ph/docs/make-on-demand-payments-using-a-vaulted-card>
- Fees: **unverified** (no public pricing page found).

### Dragonpay

- Lists a Recurring Payments product and Lifetime IDs (reusable references for over-the-counter/bank payments) in its API and merchant form, but no recurring API was found. Lifetime IDs suit "customer pays each month by hand", not auto-charge. <https://www.dragonpay.ph/wp-content/uploads/Dragonpay-PS-API-v2-latest.pdf>, <https://www.dragonpay.ph/wp-content/uploads/Dragonpay-Merchant-Application-Form-latest.pdf>
- Fees, webhooks, API quality: **unverified**.

### Paddle (merchant of record)

- 5% + 50¢ per transaction; Paddle is merchant of record and collects and files sales tax. <https://www.paddle.com/pricing>
- Philippines is a supported buyer country but priced in **USD**, not PHP (PHP is not in the currency column). <https://developer.paddle.com/concepts/sell/supported-countries-locales.md>
- Paddle charges 12% PH VAT on B2C sales. <https://www.paddle.com/help/sell/tax/which-countries-does-paddle-charge-sales-tax-or-vat-for>
- **Unverified:** whether a Philippine-based seller can sign up, and whether GCash/Maya are offered.

### Lemon Squeezy

- The pricing page says it "is no longer accepting new sign-ups and will shut down on March 31, 2027." Ruled out. <https://www.lemonsqueezy.com/pricing>

## 3. Google Play Billing (v2)

- **Merchant account:** the Philippines supports developer and merchant registration; default developer currency PHP. <https://support.google.com/googleplay/android-developer/answer/9306917?hl=en>
- **Local price tiers:** Play converts prices to local currency; per-country ranges are on the supported-locations table. **The PHP min/max was not readable by our fetcher: unverified.** <https://support.google.com/googleplay/android-developer/answer/10532353?hl=en>
- **Service fee on subscriptions:**
  - Today, in markets not yet moved to the new structure: 15% for auto-renewing subscriptions, regardless of earnings. <https://support.google.com/googleplay/android-developer/answer/112622>
  - New structure: 10% on subscriptions plus a billing fee (5% in US/UK/EEA; "details for other regions are forthcoming"). It reaches "Rest of World", which includes the Philippines, on **30 September 2027**. <https://support.google.com/googleplay/android-developer/answer/16954621?hl=en>
- **Buyer payment methods in PH:** cards; carrier billing (Dito, Smart, Sun); e-wallets **GCash** (fully verified account), **PayMaya**, ShopeePay; PayPal; cash at 7-Eleven/ECPay (not for subscriptions). The page doesn't say whether GCash/Maya work for subscriptions. <https://support.google.com/googleplay/answer/2651410?hl=en&co=GENIE.CountryCode%3DPH>
- **VAT:** for developers located in the Philippines, the developer is responsible for "determining, charging, and remitting VAT" on PH purchases. For developers outside the Philippines, Google does it. If a PH developer is not VAT-registered, Google applies VAT on its service fee. <https://support.google.com/googleplay/android-developer/answer/138000?hl=en>

## 4. Tax (official sources only; not tax advice)

- RA 12023 (signed 2 Oct 2024) applies 12% VAT to digital services consumed in the Philippines. Resident and nonresident providers are both liable to assess, collect and remit it. Nonresident providers remit on sales to non-VAT-registered consumers and can't claim input tax. VAT-registered business buyers withhold it themselves. <https://lawphil.net/statutes/repacts/ra2024/ra_12023_2024.html>, <https://bir-cdn.bir.gov.ph/BIR/pdf/RA12023.pdf>
- Implementing rules: RR 3-2025 <https://bir-cdn.bir.gov.ph/BIR/pdf/RR%203-2025.pdf>. RMC 47-2025 sets nonresident liability from 2 June 2025 (per its digest) <https://bir-cdn.bir.gov.ph/BIR/pdf/RMC%20No.%2047-2025%20Digest.pdf>.
- The registration threshold is referenced to NIRC §109(CC). The peso amount (commonly quoted as ₱3M) was **not confirmed** on an official page here.
- Merchants of record: Paddle collects 12% PH VAT on B2C (§2). With PayMongo, Xendit, Maya or Dragonpay, **we** are the seller and handle VAT. With Play, a PH-based developer also handles VAT itself (§3).

## 5. Recommendation

**v1 web billing: PayMongo.** It is PH-native, PHP-only, and has a real Subscriptions API (monthly and yearly plans, automatic card/Maya collection, retries, subscription webhooks). It needs no foreign entity, and its fees are published. Xendit is the close second: better retry and multi-token design and Maya recurring, but its pricing page couldn't be verified, and GCash recurring is contradictory in its own docs. Stripe needs a US/SG entity. Paddle can't price in PHP. Lemon Squeezy is closing.

- **Trial in our own DB, no card:** on first scan write `trial_started_at`, and end the trial at `min(started + 7 days, page 30)`. Only create a PayMongo subscription when the user chooses to pay, so no provider trial is needed.
- **GCash users:** GCash can't be auto-charged through PayMongo subscriptions. Offer it as a one-off "buy 1 month / 1 year" Checkout that extends `current_period_end`, with no auto-renew.
- **Before launch:** ask PayMongo support to enable subscriptions (required), and confirm that yearly plans and the Maya recurring flow work in test mode.

**What the server stores so web and Play grant the same Premium.** Use one `entitlements` row per user as the only thing the app checks; `is_premium = now() < premium_until`.

- `user_id`
- `source` (`trial` | `paymongo` | `paymongo_oneoff` | `google_play`)
- `plan` (`monthly` | `yearly`)
- `status` (`trialing` | `active` | `past_due` | `canceled` | `expired`)
- `premium_until` (timestamptz)
- `auto_renew` (bool)
- `provider_customer_id`
- `provider_subscription_id` (PayMongo subscription id or the Play `purchaseToken`)
- `updated_at`

The trial needs `trial_started_at` and `trial_pages_used` on the user.

Every provider event updates this row, and only our server writes it:

- PayMongo webhooks: `subscription.invoice.paid` extends `premium_until`; `subscription.past_due`/`.unpaid` changes `status`.
- Play Real-time Developer Notifications plus a server-side purchase check through the Google Play Developer API. **Not researched here.**

Keep a `billing_events` log (provider, event id, raw payload) for idempotency and audit. Block a second active subscription from the other source, so a user doesn't pay twice.
