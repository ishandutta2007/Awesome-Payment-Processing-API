# Awesome-Payment-Processing-API 💳

![Banner](assets/banner.svg)

## Top Payment Processing API Ecosystem 🏆

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on REST APIs, Payment Orchestration & Self-Hosted Payment Stacks*  

**Last updated: March 2026** 📅

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Payment Processing APIs**. These tools let developers accept payments programmatically—creating payment intents, charging cards, handling refunds, and managing subscriptions through REST endpoints, SDKs, and webhooks. The category spans established PSPs (Stripe, Adyen, Braintree), regional players (Razorpay, Mollie), and open-source alternatives that expose Stripe-compatible or crypto-native APIs.

**Examples** include Stripe API, Adyen, Braintree, Checkout.com, Square, PayPal, Razorpay, Mollie, Worldpay, Authorize.net, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, though the tools address different payment rails. **Hyperswitch** is the most complete open-source payments platform—a Rust-based orchestrator from Juspay that unifies providers, networks, and channels with a modular vault, routing, and reconciliation. **Zoneless** offers a **Stripe-compatible API** for stablecoin payments, with SDKs that mirror Stripe's Python and Node shapes. **FractalPay** provides a Stripe-shaped API for multi-chain crypto payments with post-quantum signatures. The gap versus SaaS is **card network connectivity**—no open-source project is a registered card acquirer. Open-source gives you orchestration and crypto rails; card payments still require a licensed PSP.

---

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites. ⭐

---

## Table of Contents 📋

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Support](#support-)
- [Star History](#star-history)

---

## Sector Overview & Market Dynamics 🌍

The global payment processing market was valued at **~$89.5 billion in 2024** and is projected to reach **$200+ billion by 2030** (CAGR ~14-15%). The sector is **moderately concentrated** at the top (Stripe, Adyen, PayPal/Block, Worldpay dominate enterprise volume) but **highly fragmented** in the mid-market and SMB segments where regional PSPs, vertical-specific processors, and emerging orchestration layers compete. No single "winner-take-all" dynamic exists due to geographic licensing requirements, card network regulations, and diverse merchant needs (online vs. in-person, subscription vs. marketplace, crypto vs. fiat).

---

## SaaS/Hosted Platforms 🏢

Sorted by **company size (revenue/valuation, descending)** 📊

| Rank | Platform | Pricing (Specific) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) | Best For |
|------|----------|-------------------|-------------------------|-----------------------------------|----------|
| 1 | **PayPal** | 2.99% + $0.49/transaction (US cards); 3.49% + $0.49 (Venmo); 0.75% ACH (capped $5) | No free tier; sandbox only for testing | **$29.8B revenue (2024)** • $85B market cap (2025) | Businesses wanting wallet + card processing |
| 2 | **Stripe** | 2.9% + $0.30/card (US); 1% extra for intl cards; 0.8% ACH (capped $5); Billing 0.7% sub volume | No free tier; Stripe Atlas gives $2.5K credits + $500 Treasury bonus | **$5.1B revenue (2024)** • ~$159B valuation (2025) | Developers wanting broadest API surface |
| 3 | **Worldpay** | IC++ pricing: €0.13 fixed + interchange + scheme fees; debit ~0.2-0.3%, credit ~0.3-0.9% + auth fees | No free tier; custom quote required | **$4.9B revenue (2023)** • $24.25B acquisition value (2026) | Large enterprises needing detailed reconciliation |
| 4 | **Block (Square)** | 2.6% + $0.10 (in-person); 2.9% + $0.30 (online); 3.5% + $0.15 (keyed-in); Afterpay 6%+$0.30 | No free tier; 30-day free trial on hardware | **$24.2B revenue (2025)** • $45B market cap (2025) | SMBs wanting integrated POS + online |
| 5 | **Adyen** | €0.13 fixed + payment method fees (iDEAL €0.22; Amex 3.95%; MC/Visa IC++ + 0.60%) | No free tier; sandbox only | **€1.6B net revenue (2024)** • €40B+ market cap (2025) | Enterprise unified commerce (online + in-person) |
| 6 | **Checkout.com** | Custom IC++/blended rates per merchant profile; volume discounts; free for registered charities | No free tier; custom quote; charities get free processing | **$12B valuation (2025)** • profitable 2024, ~$1B+ revenue est. | Enterprise merchants wanting OAuth + unified tokens |
| 7 | **Braintree** | 2.89% + $0.29 (US cards); 3.49% + $0.49 (Venmo); 0.75% ACH (capped $5); +1% intl | No free tier; sandbox only | Part of **PayPal ($29.8B revenue)** • acquired $800M (2013) | PayPal ownership with card flexibility |
| 8 | **Razorpay** | 2.70% + $0.30 (US cards); 2.8% + ₹3 (India domestic); volume discounts >$12M/yr | No free tier; sandbox + test mode | **$700M+ ARR (2024 est.)** • $7.5B valuation (2023) | India/SEA businesses, developer-friendly |
| 9 | **Mollie** | €0.25 + method fees (iDEAL €0.29; Bancontact €0.25; cards 1.8%+€0.25; PayPal 2.8%+€0.25) | No free tier; sandbox + €50 free credit on signup | **€150M+ revenue (2023)** • €6.5B valuation (2022) | European businesses wanting simple PSP |
| 10 | **Authorize.net** | 2.9% + $0.30/transaction + $25/mo gateway fee; $0.10 daily batch; $15/mo for CIM | No free tier; sandbox only (no load testing) | Part of **Visa** (acquired 2010) • legacy gateway | Businesses already on Authorize.net |

> **Note on Free Tiers**: Most enterprise PSPs don't offer perpetual free tiers—only sandbox/test environments. Stripe Atlas and Razorpay's test mode are the closest to "free credits." For true free processing, see open-source options below.

---

## Open-Source GitHub Projects 🛠️

Sorted by **GitHub_Stars (descending)** ⭐ | Badges link to stargazers pages

| Project | GitHub_Stars | Language | Description |
|---------|-------|----------|-------------|
| **[Hyperswitch](https://github.com/juspay/hyperswitch)** | [![GitHub Repo stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social)](https://github.com/juspay/hyperswitch/stargazers) | Rust | Open-source, composable payments platform • PCI compliant • SaaS & Self-host • Connects to multiple payment/payout/fraud/vault/tokenization providers • Intelligent routing & revenue recovery • Cost observability & reconciliation |
| **[Lago](https://github.com/getlago/lago)** | [![GitHub Repo stars](https://img.shields.io/github/stars/getlago/lago?style=social)](https://github.com/getlago/lago/stargazers) | Go | Billing & monetization for AI/software companies • Real-time metering, pricing, billing, invoicing • Lago Cloud for human & AI agent customers |
| **[Polar](https://github.com/polarsource/polar)** | [![GitHub Repo stars](https://img.shields.io/github/stars/polarsource/polar?style=social)](https://github.com/polarsource/polar/stargazers) | Python | Billing platform for the intelligence era • Usage-based, subscriptions, hybrid pricing |
| **[BTCPay Server](https://github.com/btcpayserver/btcpayserver)** | [![GitHub Repo stars](https://img.shields.io/github/stars/btcpayserver/btcpayserver?style=social)](https://github.com/btcpayserver/btcpayserver/stargazers) | C# | Free, open-source, self-hosted Bitcoin payment processor • No fees • Full control over funds |
| **[nextjs-subscription-payments](https://github.com/vercel/nextjs-subscription-payments)** | [![GitHub Repo stars](https://img.shields.io/github/stars/vercel/nextjs-subscription-payments?style=social)](https://github.com/vercel/nextjs-subscription-payments/stargazers) | TypeScript | Clone, deploy, customize a SaaS subscription app with Next.js • Stripe + Supabase + Prisma |
| **[x402](https://github.com/x402-foundation/x402)** | [![GitHub Repo stars](https://img.shields.io/github/stars/x402-foundation/x402?style=social)](https://github.com/x402-foundation/x402/stargazers) | TypeScript | A payments protocol for the internet • Built on HTTP • 402 Payment Required standard |
| **[Omnipay](https://github.com/thephpleague/omnipay)** | [![GitHub Repo stars](https://img.shields.io/github/stars/thephpleague/omnipay?style=social)](https://github.com/thephpleague/omnipay/stargazers) | PHP | Framework-agnostic, multi-gateway payment processing library for PHP 5.6+ • 50+ gateways |
| **[Kill Bill](https://github.com/killbill/killbill)** | [![GitHub Repo stars](https://img.shields.io/github/stars/killbill/killbill?style=social)](https://github.com/killbill/killbill/stargazers) | Java | Open-Source Subscription Billing & Payments Platform • Multi-gateway, dunning, invoicing |
| **[YouPI-PG](https://github.com/youpi-pg/YouPI-PG)** | [![GitHub Repo stars](https://img.shields.io/github/stars/youpi-pg/YouPI-PG?style=social)](https://github.com/youpi-pg/YouPI-PG/stargazers) | JavaScript | Self-hosted UPI & COD payment gateway • Zero platform fees • Dynamic QR • WhatsApp OTP |
| **[USDT Payment Gateway](https://github.com/DigitalShieldOfficial/USDT-Payment-Gateway)** | [![GitHub Repo stars](https://img.shields.io/github/stars/DigitalShieldOfficial/USDT-Payment-Gateway?style=social)](https://github.com/DigitalShieldOfficial/USDT-Payment-Gateway/stargazers) | Python | Lightweight USDT/USDC gateway • Multi-chain • Integration guides, SDK docs, merchant demos |
| **[pay-rails/pay](https://github.com/pay-rails/pay)** | [![GitHub Repo stars](https://img.shields.io/github/stars/pay-rails/pay?style=social)](https://github.com/pay-rails/pay/stargazers) | Ruby | Payments for Ruby on Rails apps • Multi-gateway, subscriptions, webhooks |
| **[Open Bank Project (OBP-API)](https://github.com/OpenBankProject/OBP-API)** | [![GitHub Repo stars](https://img.shields.io/github/stars/OpenBankProject/OBP-API?style=social)](https://github.com/OpenBankProject/OBP-API/stargazers) | Scala | Open-source RESTful API platform for banks • Open Banking, XS2A, PSD2, Open Finance |
| **[Meteroid](https://github.com/meteroid-oss/meteroid)** | [![GitHub Repo stars](https://img.shields.io/github/stars/meteroid-oss/meteroid?style=social)](https://github.com/meteroid-oss/meteroid/stargazers) | Rust | Open-source billing platform • Usage-based, subscription, hybrid pricing • Metering, plans, credits, invoicing |
| **[Zoneless](https://github.com/zonelessdev/zoneless)** | [![GitHub Repo stars](https://img.shields.io/github/stars/zonelessdev/zoneless?style=social)](https://github.com/zonelessdev/zoneless/stargazers) | TypeScript | Open-source Stripe-compatible API for stablecoins • Checkout, subscriptions, marketplace payouts |
| **[Bitcart](https://github.com/bitcart/bitcart)** | [![GitHub Repo stars](https://img.shields.io/github/stars/bitcart/bitcart?style=social)](https://github.com/bitcart/bitcart/stargazers) | Python | Free, open-source self-hosted payment processor • BTC, LTC, BCH, XMR, ETH, TRX, USDT+ |

### Additional Strong Open-Source Options

- **TPT Pay** — Open-source Stripe alternative (MIT) with a **double-entry ledger** and **sovereign credit blockchain**. **CardNetworkAdapter interface** ships with `SandboxAdapter`; production adapters are planned. **Critical caveat**: **pre-release**—payment intents are "in progress," API compatibility is "planned," and the credit chain is a simulator with no consensus or networking. **Best for**: teams wanting a reference architecture for ledger design and adapter abstraction; **not production-ready**.

**Frameworks for building custom systems**: For **enterprise-grade payment orchestration** across multiple PSPs, **Hyperswitch** is the most complete open-source option—Rust-based, ~10K TPS, modular vault/routing/reconciliation. For **stablecoin payments with a Stripe-compatible API**, **Zoneless** offers checkout, subscriptions, and marketplace payouts with SDKs that mirror Stripe's shapes. For **multi-chain crypto payments with post-quantum signatures**, **FractalPay** provides a Stripe-shaped API with VAID-1 attestation. **No open-source project is a registered card acquirer**—card payments require a licensed PSP (Stripe, Adyen, Braintree) for network connectivity, BIN sponsorship, and settlement.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer ⚖️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Orchestration vs. acquiring are distinct layers**: **Hyperswitch** orchestrates across PSPs but does not acquire card payments itself. **Zoneless** and **FractalPay** handle crypto/stablecoin rails—not card acquiring. **No open-source project is a registered card acquirer**—card payments require a licensed PSP for network connectivity, BIN sponsorship, and settlement.
- **Stripe's PaymentIntent is the de facto API pattern**: Zoneless and FractalPay both explicitly model their APIs on Stripe's shapes—PaymentIntents, customers, checkout sessions, webhooks. This reduces migration friction but does not guarantee full Stripe API compatibility.
- **Crypto payment APIs carry regulatory and custody risk**: Zoneless settles in USDC on Solana. FractalPay supports nine blockchains with post-quantum signatures. Verify your jurisdiction's rules on crypto payment acceptance, KYC/AML obligations, and tax reporting before committing.
- **TPT Pay is pre-release**: Payment intents are "in progress," production card network adapters are "planned," and the API compatibility is not yet green. Do not deploy it as a production payment processing solution.

---

## Support 💝

Thank you for using Awesome-Payment-Processing-API! If you find this list helpful, please consider:

- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing your favorite payment tools
- 📢 **Sharing** with fellow developers and payment engineers
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained for the community!

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Payment-Processing-API&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Payment-Processing-API&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Payment-Processing-API&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Payment-Processing-API&type=date&legend=top-left)

---

**Made for payment engineers, platform architects, and developers evaluating payment processing API and orchestration infrastructure.**  

Let's be honest about the gap between open-source orchestration/crypto APIs and licensed card acquiring. 💪
