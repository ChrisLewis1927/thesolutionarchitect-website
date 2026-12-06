---
title: "Ingress and egress: understanding which way network traffic flows"
date: 2026-12-06T11:46:00.000Z
category: Cloud
excerpt: >
  What is the difference between ingress and egress? This article explains how
  network traffic flows between systems, how stateful and stateless firewalls
  handle connections, and why outbound traffic matters when designing secure and
  cost-effective architectures.
author: The Solution Architect
---
When designing an application, you'll often need to consider how users and other systems reach it, which ports need to be open and which components should be able to communicate with each other.

Two terms come up regularly in these conversations, **ingress** and **egress**, and they simply describe the direction in which network traffic is travelling.

The catch is that the direction depends on where you're standing. Once you understand that, it becomes easier to see how firewalls make decisions, why a private server can still reach the internet and how outbound traffic can become a security risk.

# **What ingress and egress actually mean**

Both terms describe traffic crossing a boundary:

* **Ingress (inbound):** Traffic entering a network, system or application.
* **Egress (outbound):** Traffic leaving a network, system or application.

Think of it like people entering and leaving an office. Whether someone is entering or leaving depends on which building you're looking at.

When someone visits a website, their browser sends a request to a web server. From the server's perspective, that request is ingress, while the response it sends back is egress. A normal interaction therefore involves traffic travelling in both directions.

Neither term tells you whether the traffic is good, bad, [trusted or untrusted](https://thesolutionarchitect.uk/the-end-of-the-trusted-network). It simply describes which way it is going.

It's also important to distinguish between the direction of traffic and which system initiated the connection. Receiving inbound traffic does not necessarily mean accepting a new inbound connection. It could simply be receiving a response to a request the system made earlier.

# Direction depends on where you're standing

When an application queries a database, the query is egress from the application's perspective and ingress from the database's perspective. When the database returns the results, the traffic travels in the opposite direction.

| Traffic        | Application perspective | Database perspective |
| -------------- | ----------------------- | -------------------- |
| Database query | Egress                  | Ingress              |
| Query results  | Ingress                 | Egress               |

This is why ingress and egress only make sense relative to a particular boundary, whether that's a server, a subnet, a network or an entire cloud environment.

A query between two servers can be egress from one and ingress to the other without either touching the public internet.

When documenting an architecture, being clear about which boundary you're referring to helps avoid confusion when discussing network access and firewall requirements.

# How firewalls use ingress and egress rules

Firewalls use inbound and outbound rules to control which network traffic is permitted.

An ingress rule might allow HTTPS traffic on port 443 so users can reach a website. Another might allow connections to a PostgreSQL database on its [default port of 5432](https://www.postgresql.org/docs/current/runtime-config-connection.html), but only from the application servers that need to use it.

Egress rules control which outbound traffic is permitted. An application that calls an external payment provider over HTTPS could, for example, have its outbound access restricted to that provider, using a firewall capable of identifying the required destination.

However, allowing a connection doesn't always mean creating separate rules for both directions.

## Stateful firewalls

A [stateful firewall](https://csrc.nist.gov/glossary/term/stateful_inspection) tracks the state of network connections and uses that information when deciding whether traffic should be permitted.

If an application is allowed to initiate an outbound HTTPS connection, the firewall can automatically permit the associated return traffic without requiring a separate inbound rule.

The same principle applies in the opposite direction. If a web server is allowed to accept an inbound connection, the associated response can be permitted without a separate outbound rule for that connection.

## Stateless firewalls

A stateless firewall evaluates traffic without tracking the state of individual connections. Its rules therefore need to permit both the original traffic and the return traffic.

This is where port numbers become important.

When a client establishes a TCP connection to a web server on port 443, it typically uses a temporary source port, known as an ephemeral port. The server sends its response back to that temporary port, rather than to port 443 on the client.

A stateless firewall needs rules that account for both directions of that traffic.

AWS provides a good example of this distinction. Its [security groups are stateful](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html), while its [network access control lists (NACLs)](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html), which operate at the subnet level, are stateless.

Understanding the difference helps explain why a connection might fail even when the destination port appears to be open.

# Outbound access does not mean inbound access

A common networking requirement is to allow a server to initiate outbound connections without allowing external systems to initiate connections to it.

An application server might need to download software updates or communicate with an external API, but there may be no reason for anyone on the internet to connect directly to it.

For IPv4 networks, one common way of achieving this is through Network Address Translation (NAT).

The server's outbound traffic passes through a NAT device, which translates its source address and, where applicable, its source port. When the response arrives, the NAT device translates the destination information so that the traffic reaches the original server.

In an outbound-only NAT configuration, external systems cannot initiate unsolicited inbound connections to the private server through that NAT device.

This is how [AWS public NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) provide internet connectivity to workloads in private subnets, when the appropriate network routes are in place.

Other NAT implementations can allow inbound connections through [static address mappings or port forwarding](https://www.rfc-editor.org/rfc/rfc3022), so it's important to understand how your particular implementation is configured.

For IPv6 workloads, AWS also provides an [egress-only internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html), which allows workloads to initiate connections to the internet while preventing unsolicited inbound internet connections.

The important distinction is that NAT, routing and firewalls serve different purposes. NAT translates addresses, routing determines where traffic travels, and firewalls control which traffic is permitted.

A server in a private subnet is therefore not necessarily isolated from the internet. It can have outbound internet connectivity without accepting connections initiated from the internet.

# Why egress deserves as much attention as ingress

It's easy to focus on ingress when designing network security: keeping unauthorised users out, protecting public endpoints and restricting access to databases.

However, unrestricted outbound access creates risks of its own.

If an application is compromised, malicious software running on it may still be able to establish outbound connections, even if an attacker cannot connect directly to the server.

Those connections could be used to transfer sensitive information outside the organisation, an activity known as [data exfiltration](https://csrc.nist.gov/glossary/term/exfiltration).

Restricting egress helps reduce that risk by limiting the destinations and services that an application can communicate with.

The challenge is understanding what the application actually needs. Modern applications often depend on external APIs, software repositories, monitoring platforms, DNS and authentication providers. Blocking outbound traffic without understanding those dependencies can prevent an otherwise healthy application from functioning.

Private connectivity can also help reduce the need for internet access.

On AWS, for example, [VPC endpoints](https://docs.aws.amazon.com/prescriptive-guidance/latest/secure-outbound-network-traffic/accessing-aws-resources.html) allow workloads to access supported AWS services without requiring an internet gateway or NAT gateway.

An application that only needs to communicate with Amazon S3 might therefore be able to use a VPC endpoint rather than requiring general internet access.

Egress filtering is not a complete defence against data exfiltration, however. An approved connection could still be misused. It should form part of a wider security approach that includes appropriate access controls, monitoring and protection of sensitive data.

# There is a cost consideration too

Egress is also a term you'll encounter when looking at cloud computing costs, although network egress and billable data transfer are not quite the same thing.

[AWS does not charge for standard data transfer into its services from the internet](https://aws.amazon.com/about-aws/global-infrastructure/global-network/faqs/), but some outbound transfers incur charges, subject to allowances and exceptions.

Data moving between Availability Zones or Regions can also incur charges, depending on the services involved and how the traffic travels between them.

The networking components themselves can introduce additional costs. AWS [NAT gateways incur hourly and data processing charges](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html), meaning that traffic passing through them can cost money even when the underlying data transfer would otherwise be free.

This is one reason AWS recommends considering VPC endpoints when a significant proportion of NAT gateway traffic is destined for supported AWS services.

[Gateway VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) for Amazon S3 and DynamoDB have no additional endpoint charges, while [interface endpoints](https://aws.amazon.com/privatelink/pricing/) have their own hourly and data processing costs. Whether an endpoint is cheaper depends on the architecture and the volume of traffic involved.

A query from an application to a database on another server is still outbound traffic from the application's perspective, but it does not necessarily incur an internet data transfer charge.

For systems that move large volumes of data, understanding the actual network path is an important part of estimating running costs.

# What this means when designing a system

When I review an architecture, I find it useful to look at the traffic from each component's perspective and ask a few questions about every connection.

* Which system initiates the connection?
* Where does the traffic need to go?
* Which protocols and ports are required?
* Which network boundaries does the traffic cross?
* What needs to be permitted for the connection and its response?
* Does the destination need to be reachable from the internet at all?
* Can outbound access be restricted to the destinations the application actually needs?
* Are there any security or cost implications associated with the chosen network path?

These questions help establish where access is necessary, where it can be restricted and whether traffic follows the path you intended.

They also help when troubleshooting connectivity problems. Rather than simply opening more ports until a connection works, you can follow the traffic through the architecture and identify which component is preventing it from reaching its destination.

The simplest way to remember it is that **ingress enters and egress exits**, as long as you're clear whose entrance or exit you mean.

The same packet can be leaving one system while entering another, and that's what makes these terms so useful when designing and securing networks.
