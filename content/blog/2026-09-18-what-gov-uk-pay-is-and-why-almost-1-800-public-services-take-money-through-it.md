---
title: What GOV.UK Pay is, and why almost 1,800 public services take money through it
date: 2026-12-05T14:11:00.000Z
category: Government
excerpt: >
  GOV.UK Pay allows public sector organisations to accept payments without
  building their own payment infrastructure. This article explains how the
  platform works, who can use it, what it costs and the architectural
  considerations involved in integrating payments into a digital service.
author: The Solution Architect
---
Renew a passport, send money to someone in prison or sign up for garden waste collection, and at some point you're going to need to make a payment. Behind each of those services, the organisation needs a secure way to collect money, confirm payments, issue refunds and make sure the money reaches the right bank account.

These are common requirements across the public sector, so it makes little sense for every organisation to develop its own solution.

GOV.UK Pay is a shared payment platform built by the Government Digital Service (GDS) to address that problem. In its first ten years, it [processed nearly £10 billion across almost 1,800 public services](https://gds.blog.gov.uk/2026/09/02/gov-uk-pay-at-10-how-it-started-and-how-its-going/).

The idea behind it is simple. Rather than asking public sector organisations to build and maintain their own payment infrastructure, give them a common platform that allows them to concentrate on delivering their services.

# **The problem it was built to solve**

Before GOV.UK Pay, many public sector organisations relied on offline payment methods, such as cheques accompanied by printed forms. Others offered online payments but redirected users to third-party payment pages that looked nothing like the government service they had started using.

This could be confusing for users, particularly when they were suddenly asked to enter their card details on an unfamiliar website. Some of these payment pages also presented accessibility problems.

Behind the scenes, organisations faced the additional work of procuring payment providers, meeting the requirements of the Payment Card Industry Data Security Standard (PCI DSS) and managing payments, refunds and disputes.

GOV.UK Pay was launched in 2016 to provide a common solution to these problems. Its first service was the Ministry of Justice's "Send money to someone in prison", which had previously relied on bank transfers and experienced difficulties matching payments to the intended recipients.

The approach separates the service's business processes from the technology needed to collect and process payments.

# **What GOV.UK Pay actually does**

GOV.UK Pay provides hosted payment pages that can be integrated into an existing digital service or used independently through payment links.

For an integrated service, the [standard payment process](https://docs.payments.service.gov.uk/payment_flow/) is relatively straightforward:

1. The service creates a payment through the GOV.UK Pay API, providing information such as the amount, a payment reference and a return URL.
2. GOV.UK Pay returns a payment identifier and a URL for the hosted payment page.
3. The service redirects the user to that page to make their payment.
4. Once the payment journey has finished, the user is redirected back to the originating service.
5. The service checks the payment status through the API before deciding what happens next.

For example, a council selling garden waste subscriptions could use GOV.UK Pay to collect the annual fee. The council's own system would manage the customer's details, subscription and collection arrangements, while GOV.UK Pay would handle the payment journey.

In the standard hosted online payment process, the user's full card details are not passed through the originating service's systems. This reduces the organisation's exposure to cardholder data and simplifies its PCI DSS compliance requirements, although it does not necessarily remove all of its compliance obligations.

GOV.UK Pay supports a range of [payment methods and related capabilities](https://www.payments.service.gov.uk/), including:

* Credit and debit card payments.
* Apple Pay and Google Pay.
* Mail Order and Telephone Order (MOTO) payments.
* Recurring payments through payment agreements and API integration.
* Full and partial refunds.
* Transaction reporting and financial reconciliation.
* Notifications of payment events through webhooks.

Recurring payments allow a service to establish an agreement with a customer and initiate subsequent payments through the API. The service remains responsible for managing when those payments are due and initiating them in accordance with the agreement.

Phone and postal payments work differently from standard online payments because staff handle the customer's card details. The part of the organisation handling those payments must therefore meet the applicable [PCI DSS requirements for MOTO payments](https://docs.payments.service.gov.uk/moto_payments).

GOV.UK Pay is [certified as a PCI DSS Level 1 service provider](https://www.payments.service.gov.uk/security/) under version 4.0.1 of the standard. Its [accessibility statement](https://www.payments.service.gov.uk/accessibility-statement) also sets out its compliance with WCAG 2.2 AA.

Organisations can customise payment pages with their own branding, and the platform supports integration with GOV.UK Forms and finance software.

# **Payment links or API integration?**

When GOV.UK Pay first launched, organisations needed a technical team to integrate with its API. The introduction of payment links in 2018 made the platform accessible to a much wider range of services.

[Payment links](https://www.payments.service.gov.uk/using-govuk-pay/) allow an organisation to create a hosted payment page without developing its own application. The link can then be shared with customers through a website, email or another appropriate channel.

For a council collecting a straightforward fee, this might be all it needs. There is little benefit in developing a separate application if the requirement is simply to allow someone to make a payment online.

API integration is more appropriate when payment forms part of a wider digital journey. A service might need to calculate the amount based on information supplied by the user, automatically update an application record when a payment succeeds or trigger another business process.

Both approaches use the same underlying payment platform. The decision is largely about how much integration and automation the service needs.

# **Who can use it, and what does it cost?**

GOV.UK Pay is [available to most public sector organisations](https://www.payments.service.gov.uk/using-govuk-pay/), including:

* Central government departments.
* Local authorities.
* The armed forces.
* The NHS, including NHS trusts.
* Emergency services.

There are some restrictions. Public sector organisations cannot use the platform for commercial activities intended to generate profit, and organisations classified as an enterprise under the Subsidy Control Act 2022 are not eligible.

GOV.UK Pay itself is [free to use](https://www.payments.service.gov.uk/cost-benefits-of-pay/). There is no platform licence fee, monthly subscription or setup charge. Organisations instead pay transaction fees to their Payment Service Provider (PSP).

That does not mean introducing payments into a service is entirely free. An organisation may still need to fund development, integration, testing, operational support and changes to its existing financial processes.

GOV.UK Pay says that creating an account takes only a few minutes and that organisations using payment links can begin accepting payments within a day. In practice, this depends on completing the necessary account setup, contractual and payment provider requirements.

# **The payment providers behind GOV.UK Pay**

GOV.UK Pay provides the payment platform and its integration capabilities, but the underlying payment processing is handled by a Payment Service Provider.

There are two main arrangements, depending on the type of organisation using the platform.

* **Worldpay:** Used through Government Banking's central contract by central government departments, arm's length bodies and NHS organisations.
* **Adyen:** The new non-Crown payment provider for organisations including local authorities, police forces and government-owned charitable groups, replacing Stripe.

On 2 June 2026, GDS [announced the appointment of Adyen](https://gds.blog.gov.uk/2026/06/02/building-for-the-future-making-change-simple-on-gov-uk-pay/) and plans to migrate around 1,000 services from Stripe. Organisations using Worldpay are unaffected by the change.

GDS is managing the technical migration centrally, with the intention of maintaining existing functionality and minimising disruption to both service teams and the people making payments.

The new contract also supports plans to introduce pay by bank, which would allow users to pay directly from their bank accounts rather than using a card.

GDS expects this to reduce payment processing costs, fraud and lost payments. However, these are anticipated benefits rather than established results across the platform. Pay by bank remains part of the published [GOV.UK Pay roadmap](https://www.payments.service.gov.uk/roadmap/), which describes plans to introduce it to an initial group of public sector services.

The change of payment provider demonstrates one of the advantages of using a shared platform. Rather than individual organisations separately procuring and integrating with new payment providers, much of that work can be managed centrally.

# **GOV.UK Pay in numbers**

GOV.UK Pay has grown considerably since its launch in 2016.

According to [GDS's tenth-anniversary figures](https://gds.blog.gov.uk/2026/09/02/gov-uk-pay-at-10-how-it-started-and-how-its-going/), published in September 2026:

* Almost £10 billion had been processed through the platform.
* Nearly 1,800 individual public services had used it.
* More than 600 organisations had adopted it.
* Processing £1 billion now took approximately five months, compared with four years at the start.

By June 2026, the platform had already processed [more than 135 million transactions](https://gds.blog.gov.uk/2026/06/02/building-for-the-future-making-change-simple-on-gov-uk-pay/).

The [GOV.UK Pay website](https://www.payments.service.gov.uk/) reports more than 1,500 live services and over 70,000 payments processed each day. The live service figure is distinct from the total number of services that have used the platform over its lifetime.

HM Passport Office, which joined in 2020, is its largest user. Annual transaction volumes have been around 6.5 to 7 million since 2022, with a record 1.11 million transactions in January 2023 alone.

Adoption within local government has also grown. GDS reports that 157 local authorities, representing 41% of UK local authorities, use the platform. Together, they processed 3.5 million transactions during the 2025-26 financial year.

Despite that growth, the reported adoption figures suggest that there is still considerable scope for wider use across local government.

GDS also reports a Net Promoter Score of +40. In its 2025 survey, 90% of respondents said they were satisfied or very satisfied with the platform, compared with 83% in 2024.

# **Where the solution architect fits in**

Using GOV.UK Pay removes the need to develop much of the underlying payment infrastructure, but there are still important architectural decisions to make.

Consider a service that charges a fee when someone submits an application. Collecting the payment is only one part of the process. The application system needs to know whether the payment succeeded, associate it with the correct application and decide whether the application can progress.

The architect needs to consider questions such as:

* How will payments be associated with application or customer records?
* What happens if the payment succeeds but the user closes their browser before returning to the service?
* How will the service prevent a user from accidentally being charged twice?
* How will failed, cancelled or incomplete payments be handled?
* How will refunds be authorised and reflected in the originating system?
* How will transactions be reconciled with the organisation's finance system?
* What happens if GOV.UK Pay or the payment provider is temporarily unavailable?

One particularly important consideration is that a user returning from a payment page does not, on its own, prove that a payment has succeeded.

The originating service should verify the payment status through the API. GOV.UK Pay also supports [webhooks](https://docs.payments.service.gov.uk/webhooks/), which allow services to receive notifications when payment events occur, independently of whether the user returns to the original service.

These notifications can help keep systems up to date, but the integration still needs to handle duplicate notifications, processing failures and retries appropriately.

Security also needs consideration. API credentials must be protected, access to payment and refund functions must be controlled, and only the necessary transaction information should be stored in the originating system.

GOV.UK Pay provides the payment capability. The architect still needs to design how that capability fits into the wider service.

# **What GOV.UK Pay does not do**

GOV.UK Pay is a payment platform, not a complete finance or accounting system.

Although it provides transaction reports, payout information and reconciliation data, the organisation remains responsible for its own financial processes. That includes matching payments against accounting records, investigating discrepancies and maintaining appropriate financial controls.

The organisation also retains responsibilities for data protection. According to GOV.UK Pay's [security and compliance documentation](https://docs.payments.service.gov.uk/security/), the originating service is the data controller for the transaction data processed by GOV.UK Pay, while GOV.UK Pay acts as its processor.

There are also decisions that the platform cannot make on behalf of a service team. It cannot determine whether a fee is appropriate, whether the service should charge users in the first place or where payment should sit within the user journey.

Those are policy, financial and service design decisions.

Finally, although GOV.UK Pay removes the platform licence and setup costs associated with some commercial alternatives, organisations still need to account for payment processing fees and the costs of integrating and operating their own services.

# **Why it matters**

GOV.UK Pay is a good example of the government-as-a-platform approach: identifying a capability that multiple public sector organisations need and providing it as a shared service.

For solution architects, the principle extends beyond payments. Before designing a new capability, it is worth establishing whether an existing platform already meets the requirements.

Reusing a suitable platform can reduce development effort, avoid unnecessary procurement and allow service teams to concentrate on the parts of a system that are specific to their organisation.

For the people renewing a passport, paying a council fee or sending money to someone in prison, none of that should matter. They simply want to complete their task and know that their payment has been made successfully.

The real measure of GOV.UK Pay is how few of the people using it have any idea it's there.
