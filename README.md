# Awesome-Payment-Processing-API

# Top Payment Processing API Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on REST APIs, Payment Orchestration & Self-Hosted Payment Stacks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Payment Processing APIs**. These tools let developers accept payments programmatically—creating payment intents, charging cards, handling refunds, and managing subscriptions through REST endpoints, SDKs, and webhooks. The category spans established PSPs (Stripe, Adyen, Braintree), regional players (Razorpay, Mollie), and open-source alternatives that expose Stripe-compatible or crypto-native APIs.

**Examples** include Stripe API, Adyen, Braintree, Checkout.com, Square, PayPal, Razorpay, Mollie, Worldpay, Authorize.net, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, though the tools address different payment rails. **Hyperswitch** is the most complete open-source payments platform—a Rust-based orchestrator from Juspay that unifies providers, networks, and channels with a modular vault, routing, and reconciliation . **Zoneless** offers a **Stripe-compatible API** for stablecoin payments, with SDKs that mirror Stripe's Python and Node shapes . **FractalPay** provides a Stripe-shaped API for multi-chain crypto payments with post-quantum signatures . The gap versus SaaS is **card network connectivity**—no open-source project is a registered card acquirer. Open-source gives you orchestration and crypto rails; card payments still require a licensed PSP.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe API](https://docs.stripe.com/api)**  
  The developer-first payments API with **PaymentIntents** as the core object—handling amount, currency, payment_method_types, customer, and future_usage . Supports cards, wallets, bank transfers, and subscriptions. **Stripe-Version** header pins API behavior. **Best for**: developers wanting the broadest API surface and ecosystem.

- **[Adyen](https://docs.adyen.com/api-explorer/Checkout/latest/post/sessions)**  
  Enterprise unified commerce API with **payment sessions** created via `POST /sessions`—configuring amount, returnUrl, countryCode, and shopperEmail . **Disputes API** automates chargeback handling with defense reason codes and document submission . **Best for**: large enterprises wanting a single provider across online and in-person channels.

- **[Braintree API](https://github.com/braintree/braintree-api-reference)**  
  PayPal-owned PSP with **133 operations** across cards, bank accounts, Apple Pay, PayPal billing agreements, and in-store payments . Endpoints include `cards.charge`, `cards.authorize`, `cards.vault`, `refunds.refundInStoreCreditCard`, and `customers.delete` . **Best for**: developers wanting PayPal ownership with card processing flexibility.

- **[Checkout.com API](https://api-reference.checkout.com/)**  
  Enterprise payment API with **unique base URLs per environment** derived from your `client_id` prefix (e.g., `https://vkuhvk4v.api.checkout.com`) . Authentication via **Secret API keys** or **OAuth 2.0** access tokens . JSON request/response bodies with standard HTTP codes. **Best for**: enterprise merchants wanting unified token management and OAuth-based authentication.

- **[Square API](https://developer.squareup.com/reference/square/orders-api/create-order)**  
  POS and payments API with **Orders** as the core object—supporting line items, discounts, taxes, fulfillments, and idempotency keys . Orders can be created with at most one fulfillment; completed orders are fully paid . **Best for**: SMBs wanting integrated in-person and online payments.

- **[PayPal REST API](https://developer.paypal.com/api/rest/)**  
  Wallet and payment processing API with **OAuth 2.0 access tokens** and JSON responses . **Third-party calls** for marketplaces use `PayPal-Auth-Assertion` (JWT identifying the merchant) and `PayPal-Partner-Attribution-Id` headers . **PayPal-Request-Id** enables idempotent retries . **Best for**: businesses wanting wallet acceptance alongside card processing.

- **[Razorpay API](https://razorpay.com/docs/api/)**  
  Asia-Pacific PSP with **RESTful APIs** and JSON responses. Gateway URL `https://api.razorpay.com/v1` for most endpoints; **Basic Auth** with Key ID and Key Secret . Available in India, Malaysia, Singapore, and the United States . **Best for**: businesses operating in India and Southeast Asia.

- **[Mollie API](https://docs.mollie.com/)**  
  EU PSP with Go SDK exposing **SubscriptionsService**, **PaymentsService**, and **ShipmentsService** . Supports subscriptions, payments, refunds, chargebacks, and vouchers (meal, gift, sports/culture) . **Best for**: European businesses wanting a developer-friendly PSP.

- **[Worldpay](https://developer.worldpay.com/)**  
  Enterprise payment API with **transaction reference queries** via `GET /paymentQueries/payments?transactionReference=...` . Response includes paymentId, lastEvent, token details, and paymentInstrument with card BIN and obfuscated PAN . **Best for**: large enterprises needing detailed transaction reconciliation.

- **[Authorize.net](https://developer.authorize.net/)**  
  Legacy payment gateway with **Developer Center**, sandbox environment, and SDKs for .NET, Java, PHP, Ruby, and Python . Authentication via **API Login ID and Transaction Key** . Sandbox is for integration testing only—load/stress testing may result in suspension . **Best for**: businesses already on Authorize.net or needing a long-established gateway.

## Open-Source GitHub Projects

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)**  
  Open-source payments platform (Rust-based) from Juspay, processing **300M+ daily transactions** and **$1T annualized TPV** . **Two offerings**: **Payments Suite** (end-to-end orchestration with checkout, dynamic routing, retries, redundancy) and **Payment Modules** (intelligent routing, vault, reconciliation, cost observability, smart retries, APM widgets) . **Architecture**: strongly typed Rust, horizontally scalable to **~10K TPS**, works with external or in-house vault, integrates with connectors beyond PSPs . **Best for**: teams wanting enterprise-grade payment orchestration without vendor lock-in.

- **[Zoneless](https://pypi.org/project/zoneless/)**  
  Open-source **Stripe-compatible API for stablecoin payments** (settles in USDC on Solana) . **Python SDK has the same shape as Stripe's**—same services, method names, parameters, and objects; migrating from `stripe.StripeClient` requires changing the import and client construction . **Features**: checkout sessions, customers, subscriptions, marketplace accounts, and payouts . **Payouts** are built and broadcast on Solana; the SDK signs with your secret key . **Webhooks** verified via `construct_event` . **Best for**: marketplaces and platforms wanting stablecoin payments with a familiar Stripe-style API.

- **[FractalPay](https://pypi.org/project/fractalpay/)**  
  Open-source **Stripe-shaped API** for **post-quantum, AI-verified, multi-chain payment gateway** (Apache-2.0) . **Nine blockchains** (8 EVM + Stellar) native; **PaymentIntents** created with amount, currency, recipient_address, and recipient_chain . **VAID-1 cryptographic attestation** on every payment; **CRYSTALS-Dilithium** post-quantum signatures . **Fee**: 0.618% per transaction . Hosted checkout via `intent.web_url`; webhook verification via `verify_webhook` . **Best for**: developers wanting a Stripe-like API for multi-chain crypto payments with post-quantum security.

### Additional Strong Open-Source Options

- **TPT Pay** — Open-source Stripe alternative (MIT) with a **double-entry ledger** and **sovereign credit blockchain** . **CardNetworkAdapter interface** ships with `SandboxAdapter`; production adapters are planned. **Critical caveat**: **pre-release**—payment intents are "in progress," API compatibility is "planned," and the credit chain is a simulator with no consensus or networking. **Best for**: teams wanting a reference architecture for ledger design and adapter abstraction; **not production-ready**.

**Frameworks for building custom systems**: For **enterprise-grade payment orchestration** across multiple PSPs, **Hyperswitch** is the most complete open-source option—Rust-based, ~10K TPS, modular vault/routing/reconciliation . For **stablecoin payments with a Stripe-compatible API**, **Zoneless** offers checkout, subscriptions, and marketplace payouts with SDKs that mirror Stripe's shapes . For **multi-chain crypto payments with post-quantum signatures**, **FractalPay** provides a Stripe-shaped API with VAID-1 attestation . **No open-source project is a registered card acquirer**—card payments require a licensed PSP (Stripe, Adyen, Braintree) for network connectivity and acquiring.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Orchestration vs. acquiring are distinct layers**: **Hyperswitch** orchestrates across PSPs but does not acquire card payments itself . **Zoneless** and **FractalPay** handle crypto/stablecoin rails—not card acquiring . **No open-source project is a registered card acquirer**—card payments require a licensed PSP for network connectivity, BIN sponsorship, and settlement.
- **Stripe's PaymentIntent is the de facto API pattern**: Zoneless and FractalPay both explicitly model their APIs on Stripe's shapes—PaymentIntents, customers, checkout sessions, webhooks . This reduces migration friction but does not guarantee full Stripe API compatibility.
- **Crypto payment APIs carry regulatory and custody risk**: Zoneless settles in USDC on Solana . FractalPay supports nine blockchains with post-quantum signatures . Verify your jurisdiction's rules on crypto payment acceptance, KYC/AML obligations, and tax reporting before committing.
- **TPT Pay is pre-release**: Payment intents are "in progress," production card network adapters are "planned," and the API compatibility is not yet green. Do not deploy it as a production payment processing solution.

---

**Made for payment engineers, platform architects, and developers evaluating payment processing API and orchestration infrastructure.**  
Let's be honest about the gap between open-source orchestration/crypto APIs and licensed card acquiring.
