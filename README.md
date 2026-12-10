# Awesome-Service-Rate-Pricing-Management

> **The definitive curated list of Service Rate & Pricing Management tools** for field service businesses (HVAC, plumbing, electrical, contracting). Compare SaaS platforms & open-source alternatives for **price books, flat-rate pricing, dynamic markup engines, schedule of rates, and quoting workflows**.

## Top Service Rate & Pricing Management Ecosystem

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Price Books, Schedule of Rates & Field Service Quoting*  

**Last updated: March 2026**

---

## 🎯 Quick Navigation

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms Comparison Table](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)
- [Support](#support)

---

## Sector Overview & Market Dynamics

The **Field Service Management (FSM) software market** is estimated at **$4.5–5.5 billion globally (2024)**, growing at ~12–14% CAGR. The **pricing & quoting sub-segment** (price books, dynamic markup engines, flat-rate catalogs) represents a specialized layer atop core FSM. The sector is **moderately concentrated** at the enterprise tier (ServiceTitan, Simpro dominate large contractors) but **highly fragmented** in the SMB/mid-market where Jobber, Housecall Pro, Tradify, Fergus, and ServiceM8 compete. No single vendor owns >25% of the total addressable market, and switching costs are moderate—data portability (price books, customer rate sheets) remains a key friction point.

**Keywords**: field service management software, price book management, flat rate pricing, service quoting tools, HVAC pricing software, plumbing estimating, electrical contractor pricing, dynamic pricing engine, material markup calculator.

---

## SaaS/Hosted Platforms

| Product | Pricing (Starting) | Free Tier / Trial | Company Size (Revenue/Valuation) | Key Pricing Features |
|---------|-------------------|-------------------|----------------------------------|---------------------|
| **[ServiceTitan](https://www.servicetitan.com/)** 🏆 | **$398/mo** (core) + **$99/user/mo** (technician) | 14-day free trial (full platform access) | **$9.5B valuation** (2024), ~$500M+ ARR | **Pricebook** as single source of truth; **Dynamic Pricing** recalculates service prices in real-time from material costs, labor, markups; **Client-Specific Pricing** with custom rate sheets for commercial accounts |
| **[Housecall Pro](https://www.housecallpro.com/)** | **$65/mo** (Solo) / **$169/mo** (Pro) / **$299/mo** (Pro+) | 14-day free trial (all features) | **$2.6B valuation** (2021), ~$150M+ ARR | **Flat-rate pricing engine**; configurable **material markups by cost tier** (e.g., 50% on $0–50, 40% on $50–100); default labor rate; **Profit Rhino** prebuilt HVAC/plumbing/electrical price books |
| **[Simpro](https://www.simprogroup.com/)** | **Custom quote** (typically $200–400+/user/mo) | 14-day free trial / demo only | **$1B+ valuation** (K1-backed), ~$200M+ ARR | **Price Book** with pre-builds, catalogue items, labor rates, service fees; **Auto-calculate** labor hours from pre-builds; **Add-on pricing**; cost-centre quoting; detailed HVAC price book guidance |
| **[Jobber](https://www.getjobber.com/)** | **$49/mo** (Core, 1 user) / **$169/mo** (Grow, 5 users) | **Free forever**: 1 user, 25 jobs/mo, basic quotes/invoices | **$2.5B+ valuation** (2024), ~$100M+ ARR | **Markup management**; optional line items with auto-updating totals; **Home Depot supplier catalog** integration for live material pricing |
| **[Tradify](https://www.tradifyhq.com/)** | **$39/user/mo** (Essential) / **$59/user/mo** (Professional) | 14-day free trial (full features) | **~$50–80M ARR** (est.), bootstrapped | **Pricing Levels** per customer group (markup %); auto-reprice on level change; fixed sell prices per level override markups |
| **[Fergus](https://fergus.com/)** | **$45/user/mo** (Standard) / **$65/user/mo** (Pro) | 14-day free trial (full features) | **~$30–50M ARR** (est.), NZ/AU-focused | **Saved templates** per job type with pre-configured labor/materials; **real-time margin** display; **per-m²/per-linear-m rates**; estimated vs. actual tracking |
| **[ServiceM8](https://www.servicem8.com/)** | **$39/mo** (Starter, 100 job credits) / **$79/mo** (Growing) | **Free forever**: 1 user, 25 jobs/mo, basic features | **~$40–60M ARR** (est.), AU-based | **Job credits** pricing (not per-user); **Completed Jobs by Category**, **Revenue by Category**, **Materials Usage** reports for pricing decisions |
| **[PandaDoc](https://www.pandadoc.com/)** | **$19/user/mo** (Essentials) / **$49/user/mo** (Business) | **Free forever**: 1 user, 5 docs/mo, e-sign only | **$1B+ valuation** (2021), ~$150M+ ARR | **CPQ** (Enterprise only); pricing tables with flat/unit/recurring fees; optional line items; e-signature; best as quoting layer paired with FSM tool |
| **[Proposify](https://www.proposify.com/)** | **$19/user/mo** (Team) / **$49/user/mo** (Business) | 14-day free trial (full features) | **~$50–80M ARR** (est.) | **Pricing tables**: flat, unit/qty, recurring, optional lines; dynamic population from Salesforce (Teams+); quoting layer, not rate management |
| **[Xero](https://www.xero.com/)** | **$15/mo** (Early) / **$42/mo** (Growing) / **$78/mo** (Established) | 30-day free trial (full features) | **$12B+ market cap** (ASX:XRO), ~$1.5B+ ARR | **Accounting back-end only**—**no schedule of rates, flat-rate catalog, or line-to-rate comparison**; trades use alongside FSM tools; Xero docs confirm it "cannot hold a schedule of rates" |

> **Sorting**: Table sorted by **Company Size (Revenue/Valuation) descending** — largest enterprises first.

---

## Open-Source GitHub Projects

| Project | GitHub_Stars | Description | Pricing Features | Gaps |
|---------|-------|-------------|------------------|------|
| **[OpenFieldService](https://github.com/clawnify/OpenFieldService)** [![GitHub Repo stars](https://img.shields.io/github/stars/clawnify/OpenFieldService?style=social)](https://github.com/clawnify/OpenFieldService/stargazers) | ![Stars](https://img.shields.io/github/stars/clawnify/OpenFieldService?style=flat-square&color=white) | Self-hosted FSM (Preact + Hono + SQLite) — alternative to ServiceTitan, Jobber, Housecall Pro. Service Type Catalog with configurable services, default pricing, durations per vertical (pest control, HVAC, plumbing, landscaping). Invoicing from completed jobs. | Service catalog with default pricing per service type; basic price list | No dynamic pricing engine, material markup tiers, customer-specific rate sheets, supplier catalog integration — pricing is manually configured per service type |
| **[Field_Service_Management](https://github.com/Beveren-Software-Inc/Field_Service_Management)** [![GitHub Repo stars](https://img.shields.io/github/stars/Beveren-Software-Inc/Field_Service_Management?style=social)](https://github.com/Beveren-Software-Inc/Field_Service_Management/stargazers) | ![Stars](https://img.shields.io/github/stars/Beveren-Software-Inc/Field_Service_Management?style=flat-square&color=white) | 100% open-source FSM app for ERPNext (TypeScript). End-to-end field service operations on ERPNext framework. | Leverages ERPNext price lists, item masters, customer pricing rules | Requires ERPNext; not standalone; general ERP pricing, not trade-native flat-rate price books |
| **[Fincas](https://github.com/Logos-Flux/fincas)** [![GitHub Repo stars](https://img.shields.io/github/stars/Logos-Flux/fincas?style=social)](https://github.com/Logos-Flux/fincas/stargazers) | ![Stars](https://img.shields.io/github/stars/Logos-Flux/fincas?style=flat-square&color=white) | Open-source Django ERP (beta) with headless Qwik storefront — orders, CRM, double-entry accounting, inventory. Price lists + customer-tier breaks for quotes/orders/invoices; coupons, tax rates, REST API. | Price lists with customer-tier breaks; coupon codes; tax rates | General-purpose commerce/back-office, not field-service-native; no trade price book structure, flat-rate templates, or labor rate management |
| **[Jawad Zafar Estimates](https://github.com/jawadzafar/wp-estimates)** [![GitHub Repo stars](https://img.shields.io/github/stars/jawadzafar/wp-estimates?style=social)](https://github.com/jawadzafar/wp-estimates/stargazers) | ![Stars](https://img.shields.io/github/stars/jawadzafar/wp-estimates?style=flat-square&color=white) | Free WordPress plugin for contractor estimating. Cost library (materials, labor, equipment, subcontract); line items with qty/unit cost/markup; client-facing proposals with optional upgrades. | Cost library with markup per line; client proposals with optional add-ons | WordPress-bound; not a full FSM platform; lightweight price book + quoting only |

> **Sorting**: Table sorted by **GitHub_Stars (descending)** — most popular first.

### Additional Strong Open-Source Options

- **ERPNext FSM Module** — Built on ERPNext (32k+ ⭐); comprehensive price lists, item variants, customer-specific pricing, but requires full ERPNext stack.
- **Odoo Field Service** (Community) — Part of Odoo (40k+ ⭐); pricelists, cost+margin pricing, but FSM features limited in Community edition.
- **Dolibarr** (12k+ ⭐) — ERP/CRM with price levels, customer discounts, but no trade-specific price book.

---

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No open-source project provides a field-service-native dynamic pricing engine or trade-specific price book management. **OpenFieldService** covers scheduling and basic service pricing but lacks markup tiers and customer rate sheets. **Fincas** is general-purpose ERP, not a ServiceTitan alternative. **Xero**, despite being listed in the prompt, explicitly cannot hold a schedule of rates.
- **Pricing models vary significantly** across the SaaS tools listed: ServiceTitan and Housecall Pro are field-service-native with automated markup engines; Jobber and Fergus are trade-focused but simpler; PandaDoc and Proposify are proposal layers, not rate management; Xero is accounting-only.
- SaaS pricing is often quote-based (ServiceTitan, Simpro) or per-user/per-plan (Jobber, Tradify, ServiceM8) and changes frequently; verify current terms before committing.
- This list does not constitute financial or operational advice; evaluate tools against your specific trade, pricing complexity, and integration needs.

---

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Service-Rate-Pricing-Management&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Service-Rate-Pricing-Management&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Service-Rate-Pricing-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Service-Rate-Pricing-Management&type=date&legend=top-left)

---

## Support

If you find this curated list helpful, please consider:

- ⭐ **Star** this repository
- 🍴 **Fork** it for your own customizations  
- 📢 **Share** it with your network
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Thank you for your support! 🙏

---

**Made for trade contractors, operations managers, and developers evaluating pricing and quoting infrastructure.**  

Let's be honest about the gap between SaaS price-book engines and open-source alternatives.
