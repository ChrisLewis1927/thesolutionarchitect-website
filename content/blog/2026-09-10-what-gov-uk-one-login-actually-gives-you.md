---
title: What GOV.UK One Login actually gives you
date: 2026-12-05T15:38:00.000Z
category: Government
excerpt: >
  GOV.UK One Login provides shared authentication and identity verification
  capabilities across government. This article explains the difference between
  authentication, identity verification and authorisation, how One Login
  integrates with digital services, and the architectural decisions teams still
  need to make when adopting it.
author: The Solution Architect
---
When a government service needs users to sign in, one of the first architectural decisions is whether to build its own account system or integrate with an existing identity platform.

Building an account system involves more than creating a sign-in page. Someone needs to manage credentials, account recovery, multi-factor authentication, security monitoring and, depending on the service, establishing the real-world identity of its users.

These are requirements that many government services have in common, which is why the Government Digital Service (GDS) developed GOV.UK One Login.

The platform provides two main capabilities: authenticating users and, where required, verifying their identity. Understanding the difference between the two is an important part of deciding how your service should use it.

#  **Where it came from**

GOV.UK One Login is not the government's first attempt at providing shared identity services.

[Government Gateway](https://www.nao.org.uk/wp-content/uploads/2011/12/n10121589es.pdf), which HMRC continues to use alongside One Login during its transition, dates back to January 2001. [GOV.UK Verify](https://www.gov.uk/government/publications/introducing-govuk-verify) went live in 2016 and closed in April 2023.

Alongside these platforms, government organisations developed their own approaches to managing user accounts and authentication. The result was a fragmented experience, with the government previously identifying [around 191 ways to create an account and 44 different sign-in methods](https://www.gov.uk/government/news/15-million-people-already-benefiting-from-reform-of-government-services-online).

For someone interacting with several government departments, this could mean creating and maintaining multiple accounts, each with its own credentials and account management processes.

GOV.UK One Login was developed to bring these experiences together through a common platform.

By September 2026, GDS reported that [23 million people were using One Login across more than 250 government services](https://gds.blog.gov.uk/2026/09/16/how-we-made-it-easier-for-millions-of-users-to-sign-into-government-services/). In November 2025, Companies House also reported that [13.2 million people had already proven their identity](https://companieshouse.blog.gov.uk/2025/11/19/verifying-your-identity-for-companies-house-with-gov-uk-one-login/) through the platform.

# **Authentication, identity verification and authorisation**

Although these terms are sometimes used interchangeably, they answer three different questions.

* **Authentication:** Can the user demonstrate that they control the account they are trying to access?
* **Identity verification:** Is the user who they claim to be in the real world?
* **Authorisation:** What is the user permitted to access or do?

GOV.UK One Login provides the first two capabilities. The consuming service remains responsible for deciding what an authenticated user is entitled to access.

For example, One Login might establish someone's identity, but it cannot independently determine whether that person is entitled to claim a particular benefit or act on behalf of a company. Those decisions depend on the business rules and information held by the relevant government service.

Understanding these distinctions helps avoid unnecessary identity checks and ensures that the right responsibilities sit with the right systems.

# Choosing the right level of authentication

GOV.UK One Login supports two documented [levels of authentication](https://docs.sign-in.service.gov.uk/before-integrating/choose-the-level-of-authentication/).

* **Cl (Credential Low):** Authentication using a username and password. The integration guidance states that this should only be used for services that do not hold personal information about their users.
* **Cl.Cm (Credential Medium):** A higher level of protection, described in the integration guidance as requiring a username and password alongside two-factor authentication. This is the default authentication level.

One Login supports security codes sent by text message or generated through an authenticator app. It also now supports [passkeys](https://www.gov.uk/guidance/using-a-passkey-to-sign-in-to-govuk-one-login), which allow users to sign in without entering their password or a separate security code.

The appropriate level of authentication depends on the information the service holds, the actions a user can perform and the consequences of unauthorised access.

The government's [guidance on using authenticators to protect an online service (GPG 44)](https://www.gov.uk/government/publications/authentication-credentials-for-online-government-services) provides further information on selecting an appropriate level of protection.

# Choosing the right level of identity confidence

Not every service that requires users to sign in also needs to establish their real-world identity.

GOV.UK One Login provides three documented [levels of identity confidence](https://docs.sign-in.service.gov.uk/before-integrating/choose-the-level-of-identity-confidence/).

* **P0 – No identity confidence:** The service does not request identity verification.
* **P1 – Low identity confidence:** Provides a basic level of assurance to help reduce the risk of accepting someone using a false or stolen identity.
* **P2 – Medium identity confidence:** Provides a greater level of assurance through additional identity checks.

Both P1 and P2 require the medium level of authentication, Cl.Cm.

The appropriate level of identity confidence should be determined by the risks associated with the service and the consequences of accepting an incorrect identity. The government's [guidance on proving and verifying someone's identity (GPG 45)](https://www.gov.uk/government/publications/identity-proofing-and-verification-of-an-individual) helps organisations make that assessment.

The distinction becomes clearer when comparing different types of government services. A service might need an account so that users can save their progress and return later, without needing to establish their legal identity. Another service might need to verify someone's identity before providing access to sensitive records or making a financial payment.

One Login also allows services to request different levels of identity confidence at different points in a user journey.

This means that a service does not necessarily need to ask someone to prove their identity as soon as they sign in. It can request identity verification later, when the user reaches a point where that additional assurance is required.

Making this decision during discovery helps avoid introducing unnecessary complexity into the user journey.

# What the integration looks like

GOV.UK One Login uses [OpenID Connect (OIDC)](https://docs.sign-in.service.gov.uk/), an identity layer built on top of OAuth 2.0.

For a development team familiar with integrating applications with an OpenID Connect identity provider, the underlying approach will be familiar.

A typical integration using the authorisation code flow works as follows:

1. The service retrieves One Login's configuration information from its discovery endpoint.
2. When a user needs to sign in, the service redirects them to the `/authorize` endpoint.
3. One Login authenticates the user and carries out any requested identity checks.
4. The user is redirected back to the service with an authorisation code.
5. The service exchanges that code for tokens through the `/token` endpoint.
6. The service validates the identity token and retrieves the required user information from the `/userinfo` endpoint.
7. The service establishes its own application session and determines what the user is permitted to access.

The service uses what One Login calls Vectors of Trust to specify the authentication and identity confidence it requires.

For example, `Cl.Cm.P2` requests the medium level of authentication and medium identity confidence.

Setting up the integration involves registering the service, obtaining a client ID, configuring redirect URLs, selecting the required authentication and identity levels, and establishing how the service will authenticate itself to One Login.

The standard approach uses a public and private key pair through a client authentication method called `private_key_jwt`. Certain third-party platforms that cannot support this approach may be granted an [exception to use a client secret](https://docs.sign-in.service.gov.uk/before-integrating/use-correct-token-authentication-method/).

One Login also supports Proof Key for Code Exchange (PKCE) and JWT-secured authorisation requests, which provide additional protection for the authentication process.

Teams can develop and test their integration using a dedicated integration environment before configuring their production service.

Although the underlying protocols are well established, the overall effort involved will depend on the complexity of the service, its existing identity arrangements, its security requirements and any migration work that needs to take place.

# What information does One Login return?

One Login provides user information through a combination of OpenID Connect scopes and additional identity claims.

The required `openid` scope provides a subject identifier, known as `sub`, which the service can use to identify the user. Optional scopes can provide information such as the user's email address or telephone number.

Where the service requires identity verification, additional [identity claims](https://docs.sign-in.service.gov.uk/before-integrating/choose-which-user-attributes-your-service-can-request/) can include:

* The user's name and date of birth.
* The level of confidence established in their identity.
* Their address.
* Passport details, where a passport was used to establish their identity.
* Driving licence details, where a driving licence was used to establish their identity.

These additional identity claims require a level of identity confidence of P2 or above. Not every identity verification journey will return every available attribute.

One Login's documentation also states that services may only request additional identity claims that are covered by their Data Protection Impact Assessment (DPIA).

The architectural principle is to request only the information the service genuinely needs. If a service requires authentication but has no business need to know someone's date of birth or passport details, there is little reason to collect and store that information.

Another important consideration is how the service identifies its users.

One Login uses a [sector identifier](https://docs.sign-in.service.gov.uk/before-integrating/choose-your-sector-identifier/) to generate a pairwise subject identifier. This allows services to identify users without relying on a single identifier shared indiscriminately across government.

Where several related services need to recognise the same users, their sector identifier configuration needs to be considered as part of the integration design.

# How users prove their identity

Where identity verification is required, GOV.UK One Login provides several ways for users to prove who they are.

The available options depend on the service, the user's circumstances and the evidence they can provide.

## Using the GOV.UK One Login app

Users with a compatible smartphone and an accepted identity document may be able to [prove their identity using the GOV.UK One Login app](https://www.gov.uk/using-your-gov-uk-one-login/proving-your-identity).

The process can involve scanning their identity document and using the smartphone's camera to scan their face. One Login uses the information collected to establish whether the identity evidence belongs to the person completing the check.

## Proving identity online

Users may also be able to prove their identity online by providing information from an accepted identity document or a UK bank account and answering security questions.

The [security questions](https://www.gov.uk/guidance/proving-your-identity-with-govuk-one-login-by-answering-security-questions) can draw on information from sources such as credit records or information held by government departments.

Depending on the available verification route, it may be possible for someone to establish their identity without photographic identification.

## Proving identity at a Post Office

An in-person route is available for eligible users where the service supports it.

The user provides information about an accepted identity document online before visiting a [participating Post Office](https://www.gov.uk/guidance/proving-your-identity-at-a-post-office). Staff scan the document and take a photograph of the user as part of the verification process.

GOV.UK says the result of the identity check is usually communicated by email within a day of visiting the Post Office.

This provides an alternative for some users who cannot complete the smartphone or online verification routes, although it still requires an accepted identity document and access to a participating branch.

Providing several ways to establish identity helps make digital government services accessible to a wider range of people. However, service teams still need to consider what happens when someone cannot successfully complete any of the available verification routes.

# Where the solution architect fits in

Integrating with GOV.UK One Login removes the need to build many of the capabilities associated with authentication and identity verification, but it does not remove the need to design how identity works within the service.

One of the most important considerations is the relationship between a One Login account and the records held by the consuming organisation.

Imagine a department introducing One Login into an existing service with several hundred thousand users. Those users may already have application records, transaction histories, permissions and existing account identifiers.

Successfully authenticating someone through One Login does not automatically establish which existing account belongs to them.

The organisation needs a secure approach to linking those records, resolving mismatches and preventing someone from incorrectly gaining access to another person's information.

Other architectural considerations include:

* How application accounts will be associated with One Login subject identifiers.
* How existing users and their records will be migrated.
* Whether several services need to recognise the same users.
* How roles, permissions and delegated access will be managed.
* How application sessions, re-authentication and logout will work.
* What happens when identity verification is unsuccessful or incomplete.
* How the service responds to an interruption in One Login's availability.
* How authentication and identity-related events will be monitored and audited.

Token validation, credential management and the secure handling of returned identity information also remain important parts of the integration.

The authentication capability may be shared, but the consuming service still has its own security requirements, application logic and operational responsibilities.

# Adopting an existing government platform

GOV.UK One Login is intended to replace the different approaches to authentication and identity verification used across government over time.

That transition is still taking place. GOV.UK's [current user guidance](https://www.gov.uk/using-your-gov-uk-one-login) explains that One Login does not yet work with every government service, including Universal Credit.

HMRC began moving new individual customers to GOV.UK One Login on [9 February 2026](https://www.gov.uk/government/news/hmrc-introducesgovukonelogin-for-new-customers). Individuals without an existing Government Gateway account began creating a GOV.UK One Login instead.

In April 2026, GDS described the migration of [existing Government Gateway users](https://gds.blog.gov.uk/2026/04/28/gov-uk-one-login-for-hmrc-how-we-made-it-happen-and-what-comes-next/) as its next priority.

This illustrates the difference between introducing One Login into a new digital service and integrating it into an established system with an existing user base.

For a new service, there may be little or no historical account information to consider. For an established service, account migration, record matching, user communications and the transition between authentication platforms can become substantial pieces of work.

The government's [guidance on using GOV.UK One Login](https://www.gov.uk/guidance/use-govuk-one-login) sets out its expectations for central government organisations adopting the platform.

Teams should establish whether One Login is appropriate for their service and engage with GDS early enough to understand the integration and onboarding requirements.

# Security, assurance and shared dependencies

Using a shared platform introduces a dependency that needs to be considered as part of the service's architecture and security assessment.

One Login handles sensitive information and provides access to a growing number of government services, making its security and availability important considerations for the organisations relying on it.

The platform has been subject to scrutiny over its security assurance.

In 2025, [Computer Weekly reported](https://www.computerweekly.com/news/366623357/Govuk-One-Login-yet-to-meet-government-cyber-security-standards-for-critical-public-services) that a GovAssure assessment had identified 21 of the 39 contributing outcomes in the National Cyber Security Centre's Cyber Assessment Framework as being met, compared with five in an earlier assessment.

These are historical findings and should not be treated as a statement of the platform's current security position.

A [parliamentary answer in January 2026](https://questions-statements.parliament.uk/written-questions/detail/2026-01-02/102629) confirmed that One Login had undergone a GovAssure assessment in 2024, that Secure by Design principles were embedded into the service and that the programme continued to work with the NCSC.

GDS has also published information about [its approach to securing One Login](https://gds.blog.gov.uk/2026/01/16/our-approach-to-keeping-gov-uk-one-login-secure/).

For organisations adopting the platform, the appropriate approach is to establish its current assurance position, understand any risks relevant to their own service and address them through the organisation's security and architecture governance processes.

Availability is another consideration. If a service depends on One Login to authenticate its users, an interruption to the authentication platform could prevent new users from accessing that service.

One Login publishes operational information through its [service status page](https://status.account.gov.uk/), including updates on authentication and identity verification incidents.

The consuming organisation still needs to understand how such interruptions affect its own service and what arrangements are needed to manage them.

# Why use GOV.UK One Login?

The main benefit of One Login is that it provides a set of complex capabilities that government organisations would otherwise need to develop, procure or operate separately.

Service teams do not need to build their own password management, multi-factor authentication or account recovery capabilities for users authenticating through One Login. Where identity verification is required, they can use the platform's existing verification processes rather than developing their own.

Users also benefit from being able to use a common account across participating government services and, where appropriate, reuse a previously verified identity.

For solution architects, the broader lesson is about distinguishing between the capabilities that make a service unique and those that can be provided by an existing shared platform.

The important questions are what level of authentication the service needs, whether identity verification is necessary, and how those capabilities fit into the wider architecture.

Those are questions worth answering during discovery, before a team commits to building an account system of its own.
