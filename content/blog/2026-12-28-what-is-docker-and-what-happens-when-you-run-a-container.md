---
title: What is Docker, and what happens when you run a container?
date: 2026-12-28T12:10:00.000Z
category: Architecture
excerpt: A parking permit fits on one page on the developer’s laptop and spills
  onto two in testing. How can Docker help, and why might running a second
  container stop residents downloading their permits?
author: The Solution Architect
---
Imagine you’re testing a council website that lets residents apply for a parking permit. You download a sample permit and at the bottom of the first page are the words ‘Valid until’.

The date’s on page two.

Which is going to be a bit of a nuisance when you come to stick it in the windscreen.

You raise it with the developer, who puts exactly the same details through the same code on their laptop and sends you back a perfectly good, single-page permit. Eventually you discover that the font they’ve used isn’t installed on the test server. The software generating the PDF has picked a slightly wider one, the list of streets covered by the permit has wrapped onto an extra line and the expiry date has dropped off the bottom of the page.

You could install the font on the test server. You’d also need to tell whoever sets up the production server, and hope somebody remembers when that server needs replacing.

Or you could include the font with the application.

That’s where **Docker** comes in. It’s a set of tools you can use to [package an application with the software and files it needs](https://docs.docker.com/learn/content/what-is-a-container/), distribute that package and run the application in isolation. The package is called an **image**. When you run the application from that image, it runs in a **container**.

# **What goes into a Docker image?**

Let’s say our council issues permits that residents print at home. Once the council approves a request, a small application written in Python produces the PDF. It fills in a template with the vehicle registration, the streets you can park on and the dates the permit covers.

To do that we need Python, the application code, a library that generates PDFs, the permit template, the council logo and, as we’ve just discovered, the right font.

The developer can describe how to put all of that together in a text file called a [Dockerfile](https://docs.docker.com/build/concepts/dockerfile/). In plain English, ours would give Docker four instructions.

- Start with an image that already has the version of Python we need.
- Install the PDF library and the other software the application uses.
- Copy in the code, the template, the logo and the font the template is set up to use.
- Set the default command to start the application.

There’s a fairly important distinction between the second and fourth points. The PDF library gets installed when you **build the image**. The application starts when you **run a container** from it. If you need another copy of the application running, you can use the image you’ve already built.

You might have spotted something missing from that list. Where are the details of your permit?

In our example the council keeps those in a database. The application looks up the details it needs when it produces each permit. That means we can use the same image to generate a permit for you, your next-door neighbour and everybody else in the street.

That gives us a useful distinction. The template goes into the image. Your registration number stays in the database until the application needs it.

# **What actually happens when you run a container?**

If you’ve watched somebody demonstrate Docker, you may have seen them type [`docker run`](https://docs.docker.com/reference/cli/docker/container/run/) followed by the name of an image.

Behind the scenes, the command line tool sends a request to the Docker daemon, the part of [Docker Engine](https://docs.docker.com/engine/) that creates and manages containers. By default, if the image isn’t already on the machine running Docker Engine, Docker tries to download it from a [**registry**](https://docs.docker.com/learn/content/what-is-a-container/). That’s a service for storing and distributing images. Docker Hub is one example.

Docker creates a new container from the image and starts the configured command. In our case, that command runs the Python application.

So where’s the container?

If you were to look at [what’s running on the Linux server](https://docs.docker.com/engine/containers/run/), you’d find the Python process. What makes it a container is the way it’s isolated. By default it has its own view of the files, running processes and network interfaces available to it. Another application on the same server can use a different version of Python without either team having to agree which version to install on the server.

This is also where the [comparison with a virtual machine](https://docs.docker.com/learn/content/what-is-a-container/) makes a bit more sense. A virtual machine boots its own operating system, including the kernel, the part that manages access to the underlying hardware. In a standard Docker setup on Linux, the containers share the kernel of the server they’re running on.

You can quite happily use both. The Linux server running our containers could itself be a virtual machine in the cloud. And if you’re wondering how you can run a Linux container on a Windows laptop, Docker Desktop can run a Linux virtual machine for you.

# **Are we running the same thing we tested?**

You’ve now tested the new image. Even the permit for the zone with the longest list of streets fits on one page.

What would you put into production? You could take the Dockerfile and build the image again. The catch is that one of the instructions might say to install the latest version of the PDF library. If a new version has come out since the test, you could end up releasing software you haven’t tested.

I’d put the image we’ve tested into a registry and use that for the release. There’s a small detail worth knowing here. In an image name like `parking-permits:v1.2`, the `v1.2` part is a **tag**. A tag [can be moved to a different image](https://docs.docker.com/build/building/best-practices/). To retrieve the exact image you tested for your production platform, you can use [its digest](https://docs.docker.com/reference/cli/docker/image/pull/#pull-an-image-by-digest-immutable-identifier), a fixed identifier for its contents.

There are things you’d quite deliberately change between environments, though. You’ll want the application on your laptop to use a database full of test records. You can have it read the database address from an [environment variable supplied when you start the container](https://docs.docker.com/reference/cli/docker/container/run/).

If you want to run the application and a test database on your laptop, [Docker Compose](https://docs.docker.com/compose/) lets you describe both containers and how they connect in a single file, then start them together with one command. You can also use it to [supply the database password separately](https://docs.docker.com/compose/how-tos/use-secrets/) so it doesn’t end up in the image.

# **Why does the download button only work some of the time?**

The council wants residents to be able to log back in and print another copy if they lose their permit. We’ve added a ‘Download permit’ button to the website and the application saves each PDF in a folder called `/permits` inside the container.

It all works perfectly well with one container in testing. Then we go live with two.

We’ve put a [load balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html) in front of them to share the requests between the two containers. Let’s say the first container handles the request to generate your permit. If your download request goes to that same container, you get the PDF. If it goes to the second, the application can’t find the file.

Both containers are running on the same server, both were created from the same image and both have a folder called `/permits`.

They’re two different folders.

Both copies of the application can look you up in the same database, check that the permit belongs to you and tell you when it expires. We haven’t given them anywhere to share the PDFs, though.

Each container has its own [writable layer](https://docs.docker.com/engine/storage/drivers/) where changes to its local files are recorded. Saving your permit in the first container leaves the original image untouched. You could start another ten containers from that image and none of them would have your PDF.

[Stop the first container and start it again](https://docs.docker.com/reference/cli/docker/container/run/) and the file is still there. Remove that container as part of a release and its writable layer goes with it. If that was the only copy of the PDF, we’ve just lost it.

On a single server we could use a named [Docker volume](https://docs.docker.com/engine/storage/volumes/), an area of storage Docker manages separately from the containers, and make the same volume available at `/permits` in both. We’d need to copy any existing PDFs into it before removing the old containers. Giving two local volumes on separate servers the same name won’t give them the same contents, though.

If we want to run the containers on different servers, we could have the application save the PDFs in a shared [object store such as Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) and record the location of each file against the permit in the database.

There’s another option, of course. Why bother keeping the PDF at all if we can just generate it again?

# **Which car did we issue the permit for?**

On Monday the council issues you a permit for your car. On Friday you pick up a new car and change the registration number in your online account.

On Saturday you click ‘Download permit’. Which registration number should appear on it?

If we generate the PDF afresh and take the registration number from your profile, you can now print a permit showing your new car. Has the council actually agreed to transfer it?

That’s a question for whoever runs the parking service. Let’s say our council wants to approve a change of vehicle before it transfers a permit. In that case I’d take the registration number from the approved permit record. Using the one on your profile could give you a very convincing piece of paper for a car the council hasn’t approved.

If all we need is another copy showing the approved details, we could generate it each time. If we need the exact document the council issued, right down to the wording on the day, I’d keep the original PDF. Either way, the website still needs to check which permit you’re entitled to download.

For this application, I’d use Docker. The code, the PDF library, the template and the font all contribute to what ends up in your windscreen, and I’d like to test and release them together. When the library needs a fix, somebody still needs to [build a new image with the updated library](https://docs.docker.com/build/building/best-practices/#rebuild-your-images-often), test it and replace the containers.

And if you’re reviewing the design, there’s a question worth asking when somebody draws those two containers on the diagram.

If we replace both containers tonight, can you still download your permit tomorrow? And which car will it be for?
