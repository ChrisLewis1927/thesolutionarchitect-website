---
title: What G-Cloud is, and why so much public sector technology is bought through it
date: 2026-12-05T12:58:00.000Z
category: Government
excerpt: GCA estimates that around £3 billion of public sector cloud spend will
  flow through G-Cloud each year. This guide explains what the framework is,
  what the five G-Cloud 15 lots cover, what changed in 2026 and how public
  sector organisations buy through it.
author: The Solution Architect
---
A council might need a new case management system, a government department might be looking for somewhere to host a digital service, or a university might need help moving away from an ageing data centre. Although their requirements are different, they all have to follow public sector procurement rules. Running a full procurement from scratch every time you need a cloud service would mean repeating a lot of work that has already been done.

G-Cloud simplifies this process by assessing suppliers and establishing the commercial terms and buying process in advance, giving public sector organisations a quicker route to the cloud services they need. The [Government Commercial Agency (GCA)](https://www.gov.uk/government/news/g-cloud-relaunches-with-biggest-upgrade-in-its-history) estimates that around £3 billion of public sector cloud spend will flow through the framework each year.

# A framework, not a shop

G-Cloud is a framework agreement. Suppliers are assessed before joining the framework and agree to a common set of commercial terms. They then publish details of the services they offer, and their pricing, allowing buyers to select suitable services under the framework's call-off rules.

That makes it rather different from browsing an online shop. The framework provides the contractual route, but the buyer still has to define what it needs, assess suitable services and follow the correct award process.

G-Cloud is run by GCA, which was formed in April 2026 when Crown Commercial Service became part of the new organisation.

# Why it was created

G-Cloud launched in February 2012, when the government wanted to reduce its reliance on large, long-term technology contracts and make it easier for smaller suppliers to sell to the public sector. The original [CloudStore announcement](https://www.gov.uk/government/news/cloudstore-opens-for-business) set a maximum contract length of 12 months, with the intention of making it easier for buyers to change suppliers and understand the cost of leaving a service before signing a contract.

G-Cloud also supported the government's wider move towards cloud-based services. Under the government's [Cloud First policy](https://www.gov.uk/guidance/government-cloud-first-policy), public cloud should be the default option, with alternatives considered where public cloud cannot meet the organisation's needs. The policy is mandatory for central government and strongly recommended for the wider public sector.

G-Cloud provides one of the main routes for putting that policy into practice. It has also retained its original focus on making public sector contracts more accessible to smaller businesses, with GCA reporting that around 90% of suppliers on G-Cloud 15 are small and medium-sized enterprises.

# What you can buy

G-Cloud 15 is split into five lots, each covering a different category of cloud service.

* **Lot 1a – Infrastructure and platform services:** Infrastructure as a Service (IaaS) and Platform as a Service (PaaS), including compute, storage, networking and managed platforms used to build and run systems.
* **Lot 1b – Higher classification infrastructure and platform services:** Similar infrastructure and platform services, but intended for data classified above OFFICIAL, where additional security requirements apply.
* **Lot 2a – Infrastructure software:** Infrastructure Software as a Service (I-SaaS), covering cloud-delivered software used to run and manage infrastructure.
* **Lot 2b – Software as a Service:** Ready-made applications that an organisation subscribes to rather than developing and hosting itself.
* **Lot 3 – Cloud support services:** Services that help organisations adopt and operate cloud technology, including migration, implementation, configuration and ongoing operational support.

Each lot contains defined cloud services with published service information and pricing.

The important distinction is between buying a cloud service and commissioning a team to build something bespoke. An organisation looking for support migrating an existing system to the cloud might find what it needs on G-Cloud. If it needs a multidisciplinary team to design and build an entirely new digital service, GCA points buyers towards frameworks such as [Digital Outcomes and Specialists 7](https://thesolutionarchitect.uk/what-digital-outcomes-and-specialists-7-is-and-how-the-public-sector-buys-digital-teams-through-it).

# What changed with G-Cloud 15

G-Cloud 15 opened for public sector use in August 2026, and GCA describes it as the biggest upgrade in the framework's history. It brings the previously separate Cloud Compute 2 framework together with the G-Cloud 14 lots under a single agreement valued at around £14 billion over four years. Suppliers have also undergone a more extensive assessment covering quality, technical ability and price.

One of the more significant changes is how buyers can award contracts. Under G-Cloud 14, Lots 1 to 3 only allowed direct awards. G-Cloud 15 allows buyers to award contracts with or without competition across every lot, giving organisations more flexibility in how they approach complex requirements.

Contract lengths have also increased.

Under G-Cloud 14, contracts could run for up to 36 months, with an optional 12-month extension. G-Cloud 15 allows initial contracts of up to five years for the hosting lots (1a and 1b), with optional extensions of up to three years. For the remaining lots, the initial term can be up to four years, with optional extensions of up to two years.

For organisations undertaking large-scale cloud migrations or investing in long-term platforms, these longer contract periods provide more flexibility. However, they also make it increasingly important to consider supplier dependency, contractual commitments and how the organisation would eventually move away from the service.

G-Cloud 15 is also the first version to operate under the [Procurement Act 2023](https://www.legislation.gov.uk/ukpga/2023/54/contents), which came into force on 24 February 2025.

Previous versions of G-Cloud operated as separate framework agreements, with each version eventually replaced by the next. G-Cloud 15 uses the Act's open framework model, which allows a series of successive frameworks to operate on substantially the same terms over a four-year period.

The framework reopens to new suppliers after 18 months and again after 36 months. This gives new and growing businesses an opportunity to join without having to wait for an entirely new version of G-Cloud.

# How buying works

G-Cloud is available to a wide range of public sector organisations, including central government departments, local authorities, NHS and health bodies, education organisations, emergency services, devolved administrations and eligible charities.

There are two routes to awarding a contract.

## Award without competition

Where a requirement is relatively straightforward, an existing catalogue service can meet it and running a competition would add no value, the buyer may be able to award a contract without competition.

The buyer filters the available services against its requirements, completes the necessary checks and awards the contract to the lowest-priced service that meets those requirements.

This makes defining the requirement particularly important. If the organisation has not properly established what it needs, it risks selecting a service based on price without accounting for capabilities that are essential to its operation.

## Award with competition

Where a requirement is more complex, higher in value or needs a tailored solution, the buyer can run a competitive selection.

The organisation sets out its requirements and assessment criteria, invites eligible suppliers to tender and selects the most advantageous tender in accordance with the award criteria.

This gives buyers a way to assess competing solutions against factors beyond price, which can be particularly useful where suppliers offer different technical approaches to meeting the same requirement.

Whichever route is used, the organisation still needs to maintain an audit trail of its decisions and follow its own commercial, financial, security and architecture governance processes.

# Where the solution architect fits in

For a solution architect, G-Cloud is a route to buying technology, not a substitute for making architectural decisions.

Imagine an organisation looking to replace its case management system. There might be several suitable-looking SaaS products available through G-Cloud, but the architect still needs to establish how each would fit into the organisation's existing technology landscape.

Can the application integrate with existing systems? Does it support the organisation's identity provider? Where will its data be stored and processed? Can it meet the organisation's security, accessibility and performance requirements? What happens to the data when the contract ends?

These are architectural questions that need to be answered regardless of how the technology is purchased.

Ideally, this work starts before the procurement process. The architect can help define the functional and non-functional requirements, identify technical constraints and establish the criteria against which potential solutions will be assessed.

Getting those requirements right early on reduces the risk of discovering, after a contract has been awarded, that a service cannot integrate with an existing platform or meet an essential security requirement.

Finding a service on G-Cloud might make it easier to buy, but it doesn't necessarily make it the right solution.

# What G-Cloud does not do

A place on G-Cloud means that a supplier has passed the assessment required to join the framework. It does not mean that every service it offers is suitable or secure for every public sector organisation.

The buyer still needs to understand what data will be processed, [where responsibility sits](https://www.ncsc.gov.uk/collection/cloud/understanding-cloud-services/cloud-security-shared-responsibility-model) between the customer and supplier, what security controls are available and how the service will be configured.

The National Cyber Security Centre's 14 [Cloud Security Principles](https://www.ncsc.gov.uk/collection/cloud/the-cloud-security-principles) are designed to help organisations assess whether a cloud provider meets their security requirements. However, as the NCSC points out, choosing a suitable provider and configuring its services securely are separate activities.

The buyer also retains responsibilities for data protection. Where an organisation determines the purposes and means of processing personal data and uses a cloud provider to process that data on its behalf, the organisation remains the controller and the provider acts as its processor.

The [Information Commissioner's Office (ICO)](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/contracts-and-liabilities-between-controllers-and-processors-multi/responsibilities-and-liabilities-for-controllers-using-a-processor) makes clear that controllers have responsibilities relating to both their own compliance with UK GDPR and that of the processors they use.

Buying through an established government framework does not remove the need for these assessments.

# Price isn't the whole story

G-Cloud services publish their pricing, making it easier for buyers to compare costs. However, the published price is only part of what an organisation will actually spend over the lifetime of a service.

A SaaS application might have a relatively low subscription cost but require significant integration work, additional support or changes to existing business processes. A cloud hosting service might look inexpensive until storage, data transfer, monitoring, backups and ongoing operational costs are taken into account.

Buyers need to consider the whole-life cost of a service, including implementation, licensing, integration, ongoing support and what it will cost to move away from the supplier when the contract ends.

This matters particularly when awarding without competition, where the lowest-priced matching service wins, because a loosely written requirement can hand the contract to a service that's cheap but wrong.

# Final thoughts

Fourteen years on, the idea behind G-Cloud still holds. There is little benefit in asking every public sector organisation to repeat the same commercial groundwork whenever it needs to buy a cloud service.

What G-Cloud cannot do is decide what an organisation actually needs, whether a particular service is the right architectural fit or how that service should be implemented and operated.

The framework does the commercial groundwork, but the requirement, the security assessment and the exit plan are still the buyer's to get right.
