---
title: "Tightly and loosely coupled architectures: what actually depends on what?"
date: 2026-10-12T15:19:00.000Z
category: Cloud
excerpt: |-
  Tight and loose coupling describe how much one part of a system depends on
    another. Here's how those dependencies affect change, deployment and
    resilience, how APIs and queues can loosen them, and why splitting an
    application into services doesn't automatically make it loosely coupled.
author: The Solution Architect
---
Imagine a council's permit application service, where residents fill in a form, the service records the application and a receipt is sent afterwards. In one design submission can't finish until the receipt service responds, while in another the receipt is queued as work for later, so a few minutes of receipt service downtime affects them very differently. The example's invented, but it's a concrete way into coupling, which comes down to what one part of a system needs from another and what happens when that changes or fails.
 
# **What tight and loose coupling mean**
 
Coupling describes the dependencies between components, whether modules inside one application or separately running services. Tightly coupled components depend on each other's details, so changing one can force changes elsewhere, while loosely coupled ones interact through a defined interface, and AWS's [reliability guidance](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_prevent_interaction_failure_loosely_coupled_system.html) describes dependent components as needing to know only the versioned and published interface. That still leaves a dependency, just a narrower and more deliberate one, so the permit service might need a documented operation for sending a receipt without needing to know how the receipt service arranges its database tables.
 
# **There's more than one dependency to examine**
 
Calling a whole architecture "loosely coupled" hides useful detail, because a system can be loose in one kind of dependency and tight in another. The table isn't a formal classification, just four practical questions worth asking.
 
| Dependency                       | A tighter arrangement                                            | A looser arrangement                                                      |
| -------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Implementation knowledge         | Consumers rely on internal structures or implementation choices. | Consumers rely on a defined interface that hides internal decisions.      |
| Data structure                   | Several services directly use the same database tables.          | An owning service exposes data through an agreed contract.                |
| Availability during an operation | The caller must wait for another service to respond.             | Work can be accepted for later processing without waiting for the worker. |
| Change and release               | A change requires coordinated updates across services.           | Compatible changes can be tested and deployed independently.              |
 
That's why "loosely coupled in what respect?" is a far better question than counting services on a diagram.
 
# **Shared tables make your changes somebody else's problem**
 
Suppose the permit service and a reporting service both query the same application tables. The reporting service now knows the column names and how the records relate, so changing the schema, the structure of the stored data, can mean changing both services. Microsoft's [guidance on data in microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/data-considerations) recommends keeping each service's data private for exactly this reason, while noting that sharing a physical database server is fine, because the problem is shared tables.
 
![Illustrative comparison of two services accessing shared tables and a reporting service using the application service's documented API.](/images/blog/coupling-data-boundaries.png)
 
In the second design, reporting depends on an API, an application programming interface, instead. As long as the application service keeps the behaviour it has agreed to, it can change its storage freely, which is the ownership boundary in AWS's [database-per-service pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-data-persistence/database-per-service.html). The dependency hasn't vanished, though, because an incompatible API change can still break reporting, and a report fetching live data through it needs the application service to be up.
 
# **An API hides the internals but not the timing**
 
A stable API contract keeps implementations apart, but it says nothing about when the two services need to be running. In a synchronous interaction the caller waits for a response, whereas with [asynchronous messaging](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication) the sender passes the work on without waiting.
 
AWS calls the synchronous kind of dependency [temporal coupling](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_prevent_interaction_failure_identify.html), meaning the caller and its dependency have to be available at the same time, and a chain of synchronous calls stretches that dependence across every service involved. So a documented receipt API could hide the receipt service's internals perfectly, yet if submission waits for it, an outage can still stop submissions completing.
 
# **A queue lets work wait for its consumer**
 
A message queue holds work until a consumer is ready to pick it up. In the permit example, submission could hand receipt generation to a durable queue, one that stores messages so they survive a failure, and carry on as soon as that hand-off succeeds.
 
![Illustrative comparison of submission waiting for a receipt service and submission handing work to a durable queue for a receipt worker to process later.](/images/blog/coupling-time-dependency.png)
 
If the receipt worker is down for a while, accepted messages wait for it within the queue's capacity and retention limits, although the queue itself is now a dependency of submission. Queues also absorb short bursts, but Microsoft's [queue-based load levelling pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling) points out that if work keeps arriving faster than it's processed, the queue and the wait just keep growing.
 
The promise to the resident has changed too, because "your application has been received" doesn't mean "your receipt has been sent", still less "your permit has been approved", and each now needs its own status.
 
# **Publishing an event instead of calling each consumer**
 
With publish-subscribe, or pub/sub, a producer publishes an event through an intermediary such as a message broker, and interested consumers receive it through their own subscriptions without the producer calling each one, as Microsoft's [publisher-subscriber pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber) describes. An event here is simply a record of something that happened, so in our permit service an `ApplicationReceived` event could feed both receipt generation and reporting, and adding a reporting subscription wouldn't mean adding a reporting API call to the application service. The intermediary only reduces how much the producer knows about its consumers, though, and everyone still has to agree what `ApplicationReceived` means.
 
# **The work loose coupling leaves you with**
 
Loose coupling moves effort rather than removing it. A message is a contract too, so removing a field, changing what it means or sending a value a consumer can't handle can still break an integration, which is why Microsoft's pub/sub guidance recommends backward-compatible changes and versioning anything that breaks. Copies of data can also lag, because a reporting view built from events may briefly show an older state than the service that owns the data. Microsoft's [CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) calls this eventual consistency, and each service has to decide whether that delay is acceptable for what it shows.
 
Duplicates need attention as well. AWS warns against relying on exactly-once delivery, because messaging services redeliver when an acknowledgement goes missing, so consumers need to be idempotent, meaning that repeating an operation has the same effect as doing it once. Reprocessing receipt work shouldn't create a second receipt or notification, and Microsoft's [Idempotent Consumer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer) adds that deduplication doesn't guarantee message order or automatically protect the services a consumer calls downstream.
 
Then someone has to run the flow, which brings its own cost, latency and tracing challenges, as Microsoft's interservice guidance points out. If a submission succeeded but the receipt never arrived, operators need to follow that work through every step. None of this rules messaging out, but all of it belongs in the comparison with a direct call.
 
One more gap hides in the permit example, because the application could be saved and the process then fail before `ApplicationReceived` is published, leaving receipts and reporting unaware it exists. The [transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) pattern, which AWS documents, closes it by writing the application and a pending event in the same database transaction, so they commit or roll back together, while a separate process publishes the committed events afterwards and may send some twice.
 
# **A monolith isn't the same as tight coupling**
 
A monolith is deployed as a single unit, whereas microservices split an application into separately deployable services, but neither label tells you how tightly coupled the code is. James Lewis and Martin Fowler's [original description of microservices](https://martinfowler.com/articles/microservices.html) acknowledges that a large monolith can be organised around business capabilities, even if that isn't the common case. AWS lists deploying a monolithic workload as an anti-pattern, and a single deployment unit does limit independent release, but it doesn't prove the internal boundaries are poor. Equally, splitting an application into services doesn't prove they can change independently, and Microsoft's [design for evolution](https://learn.microsoft.com/en-us/azure/architecture/guide/design-principles/design-for-evolution) principle warns that decomposed applications can still be tightly coupled.
 
# **Draw the boundary around the work**
 
Loose coupling earns its keep when components need different release schedules, when later work can tolerate a consumer being down, or when producers shouldn't have to know every consumer. Some work belongs together, though, which is why Microsoft pairs loose coupling with high cohesion, and if a change keeps needing coordinated updates elsewhere, the boundaries probably need another look.
 
Something that needs an immediate answer can justify a direct request and response, and changes that must succeed or fail together may belong inside one transaction, since separate data stores make cross-service transactions harder. DORA's [comparison of architecture styles](https://dora.dev/capabilities/loosely-coupled-teams/) also credits monoliths with being simple at first and resource-efficient at small scale, so a shared deployment can be a sensible trade-off when separate releases would add little.
 
For the permit service, a reasonable option is to record the application as one coherent step and make the receipt later work, though that's a judgement on the example's assumed requirements rather than a rule. To test a real system, try a compatible internal change, a deployment and a dependency outage, then ask whether the consumer carries on without modification, whether the changed service can be released on its own and what users can still do during the outage. DORA treats independent change, testing and deployment as the practical signs of loose coupling, and they tell you far more than the number of boxes on a diagram.
