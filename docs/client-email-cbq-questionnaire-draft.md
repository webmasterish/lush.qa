# Client email draft: CBQ payment gateway questionnaire

Written 2026-11-05, revised the same day. **Sent by Bassam on 2026-11-05** as a reply-all on Jeffrey's thread, with the filled questionnaire attached. Kept as the record of what went out and why.

**Reply on:** Jeffrey's "FW: Payment Gateway for Website" (thread `1a1ab4a9968eac8c`, 2026-11-05). Reply-all, so the subject is whatever Gmail carries.

**To:** Jeffrey Flores (`jeffrey_flores@almana.com`), Dee (`moradeke_ogunbiyi@almana.com`)
**Cc:** Mario (`mario_faluh@almana.com`), Sibin (`sibin_xavier@almana.com`), Nirmal (`nirmal_varghese@almana.com`), Kumaran Ponnaiah (`kumaran_ponnaiah@almana.com`), the same people Jeffrey copied

**Attach:** `shopify/__/cbq.com.qa/CBQ Onboarding Questionnaire_2025 v10 - Lush Qatar.xlsx` (gitignored, local only).

## Why it is written this way

- **DotAim stays out of the bank's view.** Bassam's call: integration ownership is answered as "Merchant in-house (Al Mana Fashion Group)", the vendor fields say "Not applicable", and every note in the questionnaire is in Al Mana's voice. All CBQ contact goes through Al Mana; DotAim does not write to CBQ and is not copied on anything to the bank.
- **Hands off the credentials.** DotAim installs the plugin and nothing more. Gateway credentials are entered, and test transactions run, only by CBQ's representative (through store access) or Al Mana's finance team, because of their sensitivity. This is the Lush Lebanon precedent: CyberSource was installed there, the bank rep was given access, and they entered the credentials and ran the tests.
- **Scope is set by assumption, not by promise.** The Integration-Method row 15 note in the questionnaire states the basis (CBQ's own CyberSource Shopify plugin, CBQ enters credentials and tests) and asks CBQ to flag in advance anything further, such as custom development, server integration or PCI-DSS. The email asks Al Mana to bring any wider CBQ ask to us *before* agreeing to it.
- **The timeline is put where it belongs.** Account, approval, credentials and the plugin are CBQ's and CyberSource's.
- **The Declaration sheet** commits the *merchant* to completing integration. It is left unedited, as it is the bank's text; the row 15 note is what limits what that means in practice.
- **Qatar availability is settled, so it is not asked.** CBQ is listed among CyberSource's processing banks, and Qatar appears in CyberSource's supported country list (tax-calculation docs), so the CBQ route is a known one: [banks overview](https://developer.cybersource.com/docs/cybs/en-us/payments/developer/ctv/so/payments/payments-intro/payments-intro-banks-overview.html), [supported countries](https://developer.cybersource.com/docs/cybs/en-us/tax-calculation/developer/all/scmp/tax-calculation/tax-info-supported-country-regions.html).
- **Delivery mode** is answered "Own delivery (Al Mana delivery vehicles)". There is no pickup; Al Mana delivers with its own trucks.

## Still open with CBQ (asked in the questionnaire's Merchant Notes)

1. NAPS (local debit) through the plugin. The Debit-Card sheet assumes a server-redirect integration with IP whitelisting, which a Shopify store cannot provide.
2. Apple Pay / Google Pay through the plugin.

---

Dear Jeffrey, Dee,

Thank you for sharing the CBQ questionnaire. I have completed the technical sections and attached the file.

The cells highlighted in yellow need input from your side: the expected transaction values and volumes, company and contact details, CR number and expiry, the card types to accept, and whether you want any of CBQ's optional products (CBPay, invoice payment, Visa instalments). Please remove the highlighting before sending it back to CBQ.

I also added a "Merchant Notes" column to four of the sheets, next to CBQ's own notes. The questionnaire is written for custom-built websites, and many of its questions (web server IP addresses, coding language, API integration) do not apply to a Shopify store. The notes explain those answers to CBQ, so they are not read as missing information, and they set out the basis for the integration described below. They are written on Al Mana's behalf and are meant to go to CBQ as they are.

The responses are based on CBQ's own "Shopify Plugin (CyberSource)" option, which is listed in the questionnaire and is the right fit for the store. On our side, the work is limited to installing the plugin on the store. Because the gateway credentials are sensitive, they should be handled only by CBQ and your finance team. The simplest way is to give CBQ's representative access to the store, so they can enter the credentials and run the test transactions themselves. This is how the same setup was completed for Lush Lebanon. The note in the questionnaire asks CBQ to confirm this approach.

The merchant account, approval, credentials and the plugin itself all come from CBQ and CyberSource, so the timeline for those sits with them. If CBQ's reply asks for anything beyond this setup, such as custom development, a server integration or a PCI-DSS assessment, please share it with me before confirming, so we can look at what it involves.

The notes also ask CBQ to confirm two points:

1. Whether local debit cards (NAPS) can be accepted through the plugin.
2. Whether Apple Pay and Google Pay can be enabled through the plugin.

Warmest regards,
