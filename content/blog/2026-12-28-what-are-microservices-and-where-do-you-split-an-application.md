---
title: What are microservices, and where do you split an application?
date: 2026-12-28T12:38:00.000Z
category: Architecture
excerpt: The council can see your booking, the collection crew can’t and your
  sofa’s still outside. What are microservices, how do they work together and
  when would you be better off keeping things in one application?
author: The Solution Architect
---
Imagine you’ve booked a bulky waste collection with your local council. They’ve given you a reference number, confirmed they’ll be there on Thursday and asked you to leave your old sofa outside by seven in the morning.

At half past eight you watch the collection crew pick up a mattress from the house opposite, get back in the lorry and drive off.

You ring the council. The person you speak to can see your booking, reads your address back to you and confirms that, yes, they were supposed to collect a three-seater sofa this morning. They ring the depot. You’re not on the list.

As far as you’re concerned you’ve used one council service. Somewhere behind the scenes, two bits of software appear to disagree about what the council’s doing on Thursday.

So why would anyone deliberately design a system where the booking and the list of jobs sit in two different places?

# **What is a microservice?**

Residents need to see which dates are available, book a collection and cancel it if they change their minds. Staff at the depot need to allocate work to crews, plan the order they’ll visit each address and record what they’ve collected.

We could build all of that as one application. We might have a booking module and a route planning module, each with its own code and a clear set of responsibilities. We test and deploy the application as a single unit. You’ll sometimes hear this described as a [**modular monolith**](https://microservices.io/patterns/monolithic.html).

With a [**microservices architecture**](https://martinfowler.com/articles/microservices.html), we build the application as a collection of smaller services. Each runs in its own process, takes responsibility for a particular part of the work and can be deployed independently. They communicate over a network, for example by calling one another or exchanging messages.

In our case we could have a booking service and a route planning service.

The depot wants to change the way it plans the rounds so that, where possible, the same crew collects everything on a particular street. Provided it can do that with the information it already gets from bookings, the team looking after route planning can make that change, test it and put it into production without having to release a new version of the booking service.

You could run twelve copies of the original application in twelve [Docker containers](https://docs.docker.com/learn/content/what-is-a-container/). You’d still have twelve copies of the same monolith.

# **How small is micro?**

The word *micro* does rather invite you to see how small you can make things. Take a look at the booking form. There’s an address, a list of items, a calendar and a button to confirm the booking. Should we have an address service, an item service, an availability service and a booking service?

I’d start with a slightly different question. What happens if you and I both try to book the last available collection on Thursday?

Let’s keep the example simple. The depot has told us how many collections it can manage in each area each day, and for the purposes of booking, each collection takes up one slot.

We both open the calendar while there’s still a slot available. You fill in your details, I fill in mine and we both click ‘Confirm’.

Both calendars were right when we looked. The important bit happens when we try to take that last slot.

I’d give the booking service responsibility for both the bookings and the remaining slots. Let’s say we’re using PostgreSQL and we have one record for each area and date. We can ask the database to reduce the number of available slots by one, provided there’s at least one left. The check and the change are part of the same update.

Only if the update changes that record do we create the booking, keeping both changes in [one database transaction](https://www.postgresql.org/docs/current/tutorial-transactions.html). Either both changes are saved or neither is. If we can’t save your booking, we haven’t used up the last slot either.

So what happens to me? Let’s say you get there first. With [PostgreSQL’s default isolation level](https://www.postgresql.org/docs/current/transaction-iso.html), called Read Committed, my update waits if yours is still in progress. Once your booking is saved, the database checks the condition again. There are no slots left, so my update changes nothing and the application asks me to pick another day.

We could put availability and booking in separate services. We’d then need to decide what happens if one service reserves the last slot and the other fails to create the booking. How long do we hold it? Who puts it back? What if the booking succeeded but the reply never arrived?

That’s quite a lot of work to create for ourselves on the strength of a calendar having its own box on a diagram.

This is what architects mean when they talk about [drawing service boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries). We’re deciding which responsibilities belong together and where we’re prepared to manage a dependency between them.

# **Can’t they just use the same database?**

If the booking service already has a list of Thursday’s collections, why can’t the route planner just read it?

It can. Give it access to the bookings table and it could have everything it needs in a single query.

Now imagine the booking team changes the way it stores addresses. It moves the addresses into a separate table, updates the website and removes the old address columns. The booking website works perfectly well. The depot’s morning query still asks for those columns and fails.

We’ve just discovered that the booking team’s database design was also part of the route planner’s design.

With microservices, the usual approach is for [each service to manage its own data](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/data-considerations). You can do that with separate sets of tables and appropriate permissions on the same database server. You don’t need to buy a server for every box on the diagram.

In our example the booking service owns the commitment we’ve made to the resident. Route planning owns the decision to send a particular crew to that address and where the stop fits into their round.

They still need to agree how to describe a collection. The booking reference, date, collection address and items might be a sensible start. That agreement is part of the [contract between the two services](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/api-design).

The booking team can now reorganise its address tables without the depot having to rewrite a query, provided the booking service sticks to that agreement.

# **How does the depot find out about your sofa?**

One option is for the route planner to ask the booking service for Thursday’s collections when the depot starts planning the round. It could do that through an [application programming interface, or **API**](https://aws.amazon.com/what-is/api/), which defines how to ask for that information and what to expect back.

The route planner asks for the bookings and waits for a response. That’s a [**synchronous** call](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication).

If the depot produces the list once a day after bookings have closed, that might be all we need. We’d need to agree what to do if the booking service was unavailable at the time. I’d be particularly keen to make sure the screen made a distinction between ‘There are no collections on Thursday’ and ‘We couldn’t retrieve Thursday’s collections’.

They’re going to result in two very different mornings at the depot.

Alternatively, suppose the depot wants to see the work building up throughout the week so it can start planning the rounds in advance.

Each time the booking service confirms a collection it could publish an **event**, a message describing something that’s happened. We might call ours `CollectionBooked`. The route planner picks up the message and adds the collection to its list of jobs.

That’s [**asynchronous** communication](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication). The booking service can give you your reference without waiting for the route planner to do anything. Until the route planner processes the message, you’ve got a perfectly valid booking that the depot can’t yet see.

Which brings us back to the sofa.

# **What happens if the message never gets sent?**

Suppose the booking service saves your collection in its database, returns your reference and then crashes before it sends the message to the route planner.

The person answering the phone at the council can see your booking. The depot has no record of it. Both are telling you the truth.

One way of dealing with this is a [**transactional outbox**](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html). It sounds rather grand for what, in this example, is an extra table in the booking database.

When we save your booking and take the slot, we also save the outgoing message in that table, all in the same transaction. A separate process picks up the messages waiting to go out and sends them on. If the booking service falls over after the transaction completes, we still have a record of what needs sending.

There’s a catch. Suppose that process sends the message and crashes before it can mark the message as sent. When it restarts, what’s still sitting in the outbox?

Your collection. The route planner could now receive the same message twice.

We could give each event a unique reference and [have the route planner record it](https://microservices.io/post/microservices/patterns/2020/10/16/idempotent-consumer.html) in the same transaction as the new job. We tell the database that each reference can only appear once in that record of processed events. If the same message arrives again, the route planner can recognise the duplicate and skip it.

You’ll hear this described as making the operation [**idempotent**](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/). In plain English, receiving the same booking message twice still only puts one job on the list.

Which is just as well. You’ve only got one sofa.

# **Would I use microservices for this?**

If one team was building this from scratch for a single depot, I’d probably start with a modular monolith. We could keep bookings and route planning separate in the code while we worked out how the depot actually runs its rounds.

I’d be more interested in separating route planning if the depot team was developing a route planner for bulky waste, garden waste and recycling, and every improvement it made had to wait for the next release of the bulky waste website.

There’s a cost to that independence. We’ve now got two services to deploy, [monitor and support](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/microservices), along with whatever we’ve put between them. We also need to deal with cancellations. If you cancel on Wednesday evening, how does the crew find out before it leaves the depot on Thursday morning?

For our council, there’s one check I’d want in place before the lorries went out. Take the confirmed collections due that day, compare them with the jobs allocated to crews and ask somebody at the depot to investigate any differences. I’d want to know about a booking without a job and a job for a booking that’s been cancelled.

A dashboard showing that both services are up and running won’t tell you whether anybody’s coming to collect your sofa.
