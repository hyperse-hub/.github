# Vendure Plugins Platform — Category Overview

[中文](./README.md) | **English**

## Theme & Project Group Naming


| Theme       | Group Code    | Suggested Name (ZH) | Repo Short Desc                                                     |
| ----------- | ------------- | ------------------- | ------------------------------------------------------------------- |
| Hub Core    | `hub-core`    | 核心基础组             | Core platform infrastructure and extension runtime.                 |
| Hub Base    | `hub-base`    | 基础类库组             | Shared open libraries, utilities, and testing foundations.          |
| Hub Dev     | `hub-dev`     | 开发工具组             | Internal developer tools and local workflow utilities.              |
| Hub Store   | `hub-store`   | 前台交易组             | Storefront commerce features for shopping and orders.               |
| Hub Auth    | `hub-auth`    | 认证身份组             | Authentication, identity, and account access integrations.          |
| Hub Pay     | `hub-pay`     | 支付账单组             | Payments, billing, invoicing, and money-related capabilities.       |
| Hub Ship    | `hub-ship`    | 物流履约对接组           | Shipping, fulfillment, carrier integration, and tracking workflows. |
| Hub ERP     | `hub-erp`     | 供应链 ERP 组         | ERP and supply chain operations for inventory and procurement.      |
| Hub Search  | `hub-search`  | 搜索组               | Search infrastructure, indexing, and discovery experiences.         |
| Hub Content | `hub-content` | 内容管理组             | Content, SEO, widgets, and merchandising presentation tools.        |
| Hub Growth  | `hub-growth`  | 增长营销组             | Growth, campaigns, loyalty, and customer engagement features.       |
| Hub Report  | `hub-report`  | 数据报表组             | Reporting, metrics, analytics, and business insights.               |
| Hub Support | `hub-support` | 客服支持组             | Customer support, service operations, and risk handling tools.      |
| Hub Glass   | `hub-glass`   | 眼镜业务组             | Vertical solutions for optical and eyewear commerce.                |
| Hub Goofish | `hub-goofish` | 闲鱼渠道组             | Goofish/Xianyu channel kernel: multi-store accounts, featureCode bindings, checkout OPEN_API for payment-goofish. |


## 1. Platform Layer

### ⚙️ Hub Core (Infrastructure & Operations) ✅


| Package                         | Description                                                                                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `hps-plugin-hub`                | ✅ Plugin marketplace server APIs for plugin licensing and authentication.                                                                        |
| `hps-plugin-hub-client`         | ✅ Plugin marketplace client for integrating licensing and auth flows.                                                                            |
| `hps-plugin-hub-verdaccio`      | ✅ Plugin distribution registry (Verdaccio) powering the marketplace publish pipeline.                                                            |
| `hps-plugin-admin`              | ✅ Admin app container; other plugins extend menus, modules, and features on top of it.                                                           |
| `hps-plugin-core`               | ✅ Core plugin framework capabilities and base abstractions.                                                                                      |
| `hps-plugin-setting`            | ✅ Configuration and system settings management.                                                                                                  |
| `hps-plugin-storage`            | ✅ File and object storage integrations.                                                                                                          |
| `hps-plugin-data-aggregation`   | ✅ Extensible data aggregation container with optional cache orchestration and performance tuning (e.g. homepage banner, new arrivals, best sellers, reviews). |
| `hps-plugin-email`              | ✅ Base email sending and template notifications, reusable by business plugins.                                                                   |
| `hps-plugin-notification`       | ✅ Ops/system notification engine (alongside Email): event Handler → Intent → multi-channel dispatch; phase 1 Feishu (one app, many groups) + Admin config. |
| `hps-plugin-token-active-order` | ✅ Foundation for client-driven server-side order flows via token parameters.                                                                     |
| `hps-plugin-limit-rate`         | Shop API fixed-window rate limiting with tiered/API product quotas, allow/deny lists, usage metrics, and violation alerts.                        |
| `hps-plugin-ops-monitor`        | ✅ L1 host/process/PM2 ops snapshots, optional Redis heartbeat and `/ops/readyz`, plus an Admin ops monitor panel.                                |


### 🏛️ Hub Base (Open Free Libraries) ✅


| Package        | Description                                                              |
| -------------- | ------------------------------------------------------------------------ |
| `hps-common`   | ✅ Shared plugin utilities and types; free and open for integration.      |
| `hps-testing`  | ✅ Plugin testing foundations; free and open for integration.             |
| `hps-dev-kits` | ✅ UI development kits for Hps Admin.                                     |


### 🛠️ Hub Dev (Internal Tools, Not Public) ✅


| Package      | Description                    |
| ------------ | ------------------------------ |
| `dev-server` | ✅ Local development server.    |


## 2. Business Capabilities

### 🛒 Hub Store (Storefront & Order Context) ✅


| Package                             | Description                                                                                          |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `hps-plugin-favorites`              | ✅ Product favorites / wishlist.                                                                     |
| `hps-plugin-product-recommendation` | ✅ Product recommendations.                                                                          |
| `hps-plugin-review`                 | ✅ Product reviews and ratings.                                                                      |
| `hps-plugin-stock-monitor`          | ✅ Stock monitoring and restock alerts.                                                              |
| `hps-plugin-public-customer-groups` | ✅ Public customer groups.                                                                           |
| `hps-plugin-digital-product`        | ✅ Virtual/digital product display and sales.                                                        |
| `hps-plugin-feature-entitlements`   | ✅ Digital entitlement core: feature catalog, subscription plans, customer grants, trials, and quota metadata projection. |


### 🔐 Hub Auth (Authentication & Identity) ✅


| Package                  | Description                    |
| ------------------------ | ------------------------------ |
| `hps-plugin-auth-code`   | ✅ Verification-code auth.     |
| `hps-plugin-auth-github` | ✅ GitHub OAuth login.         |
| `hps-plugin-auth-google` | ✅ Google OAuth login.         |


### 💳 Hub Pay (Payments & Billing) ✅


| Package                     | Description                                                                      |
| --------------------------- | -------------------------------------------------------------------------------- |
| `hps-plugin-payment-core`   | ✅ Core payment abstractions.                                                    |
| `hps-plugin-payment-paypal` | ✅ PayPal payment integration.                                                   |
| `hps-plugin-payment-stripe` | ✅ Stripe payment integration.                                                   |
| `hps-plugin-payment-shouqianba` | ✅ Shouqianba one-time payment integration: precreate (QR/WAP), signed webhook settlement, and refund/query. |
| `hps-plugin-payment-zpay`   | ✅ ZPAY / epay one-time payment integration: payment intents, MD5-signed webhook settlement, and refund/order query. |
| `hps-plugin-reward-points`  | ✅ Reward points system.                                                         |
| `hps-plugin-digital-card`   | Digital cards / gift cards.                                                      |
| `hps-plugin-invoice`        | ✅ Order billing and invoice generation, with customer download and invoice data management. |


### 🚚 Hub Ship (Fulfillment & Carrier Integration) ✅


| Package                              | Description                                                                                                                                      |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `hps-plugin-shipping-tiered-pricing` | ✅ Storefront tiered/step shipping pricing and shipping method selection.                                                                        |
| `hps-plugin-shipping-carrier`        | ✅ Shipment tracking and status callbacks: trajectory sync, delivery updates, anomaly alerts, custom fulfillment, and logistics order creation. |
| `hps-plugin-shipping-inspect`        | ✅ Scheduled fulfillment tracking inspection for stalled or overdue shipments; publishes alerts via EventBus and can plug into the notification engine. |


### 🏭 Hub ERP (Supply Chain & ERP)


| Package                | Description                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `hps-plugin-inventory` | ✅ Supply-chain inventory ERP: inbound tracking, in-transit stock, on-hand stock, and supplier product SKU management. |


### 🔎 Hub Search ✅


| Package                   | Description                                      |
| ------------------------- | ------------------------------------------------ |
| `hps-plugin-typesense`    | ✅ Typesense search integration.                 |
| `hps-plugin-smart-search` | ✅ Smart search and retrieval enhancements.      |
| `hps-plugin-cmdk`         | ✅ Aggregated frontend Command+K search content. |


### 🗂️ Hub Content (Content Management) ✅


| Package                  | Description                                           |
| ------------------------ | ----------------------------------------------------- |
| `hps-plugin-metas`       | ✅ SEO meta management.                               |
| `hps-plugin-banner`      | ✅ Banner slots and merchandising display.            |
| `hps-plugin-topic`       | ✅ Topics / content modules.                          |
| `hps-plugin-help-center` | ✅ Help center content management.                    |
| `hps-plugin-view-widget` | ✅ Page visual components / widgets.                  |
| `hps-plugin-showcase`    | ✅ Showcase of live production projects and case studies. |


### 📣 Hub Growth (Marketing & Growth) ✅


| Package                      | Description                                                                                                      |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `hps-plugin-campaign`        | ✅ Campaign orchestration and execution.                                                                         |
| `hps-plugin-subscribe`       | ✅ Subscription and reach management.                                                                            |
| `hps-plugin-email-marketing` | ✅ Marketing email templates and bulk sending.                                                                   |
| `hps-plugin-points-shop`     | Points redemption shop: redeem points, purchase, coupons, and special-item buying.                               |
| `hps-plugin-reward-referral` | ✅ Invite / referral rewards.                                                                                    |
| `hps-plugin-affiliate`       | ✅ Affiliate program: order attribution, Facet commissions, promoter tiers, frozen settlement, and withdrawals. |
| `hps-plugin-promoter`        | ✅ Promoter distribution: promotion codes, deal attribution, and commission settlement.                          |
| `hps-plugin-membership`      | ✅ Membership tiers by annual spend, with keep/downgrade rules and points multipliers.                           |
| `hps-plugin-ugc`             | User-generated content: campaign marketplace, task claims, rewards, and content moderation.                      |
| `hps-plugin-feed`            | ✅ Standard product feeds for Facebook/Meta and Google ads.                                                      |
| `hps-plugin-sitemap`         | ✅ Standard Sitemap/index generation for ads and search crawlers.                                                |


### 📊 Hub Report (Analytics & Reporting) ✅


| Package                | Description                                                                      |
| ---------------------- | -------------------------------------------------------------------------------- |
| `hps-plugin-metrics`   | ✅ Sales metrics charts and report views.                                        |
| `hps-plugin-bookkeeping` | ✅ Project bookkeeping, income/expense ledger, monthly order import, and profit distribution settlement. |


### 🎫 Hub Support (Customer Support) ✅


| Package                     | Description                                                                                          |
| --------------------------- | ---------------------------------------------------------------------------------------------------- |
| `hps-plugin-ticket`         | ✅ Ticketing system.                                                                                 |
| `hps-plugin-assisted-order` | ✅ Assisted / proxy ordering for customers.                                                          |
| `hps-plugin-risk-control`   | ✅ Track untrustworthy customers; identify and follow shipping, refund, and malicious chargeback risks. |
| `hps-plugin-data-pipeline`  | ✅ Data jobs, processing hub, and ops data tasks (also fits scheduled marketing jobs).               |


### 🕶️ Hub Glass (Industry / Vertical) ✅


| Package                     | Description                                                                                  |
| --------------------------- | -------------------------------------------------------------------------------------------- |
| `glass-plugin-tryon`        | ✅ Eyewear AR try-on.                                                                        |
| `glass-plugin-dimension`    | ✅ Eyewear size/dimension management.                                                        |
| `glass-plugin-lens-flow`    | ✅ Lens-related business flows.                                                              |
| `glass-plugin-lens-process` | ✅ Lens processing fulfillment: order review, external lens ordering, assembly, and partner management. |
| `glass-plugin-cart-addons`  | ✅ Eyewear cart add-ons (glasses case, chain, cloth, processing fee, etc.) and independent accessory products. |
| `glass-plugin-finance`      | ✅ Generic finance: pluggable cost strategies, marketing expenses, order finance snapshots, and daily/monthly P&L (moved from hub-report). |
| `glass-plugin-social-style` | ✅ Overseas social media image pack generation: persona image management, AI wear-photo generation, and local collage composition. |
| `glass-kezvor`              | ✅ Hub Glass main app (private): full eyewear business app integrating the Hub Glass plugin suite. |


### 🐟 Hub Goofish (Goofish/Xianyu Channel) ✅


| Package                        | Description                                                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `hps-plugin-goofish`           | ✅ Goofish/Xianyu channel kernel: multi-store accounts, featureCode bindings, checkout OPEN_API, and Admin group UI. |
| `hps-goofish-protocol-sidecar` | ✅ Standalone HTTP protocol sidecar (memory/mtop backends) consumed by the Goofish plugin protocol adapter. |
