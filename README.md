# Microservices-Research-Assignment
# Kirabo Faith Kiggundu
# S24B23/083

## Introduction

Microservices is an architectural approach where a large application is broken down into small, independent services that each handle one specific function. These services communicate with each other through APIs, can be deployed independently, and can be scaled individually without affecting the rest of the system.

# How Netflix Uses Microservices

To understand how microservices work in practice, Netflix serves as one of the most well-documented and widely studied examples.

### Background

Netflix was originally built on a monolithic architecture. In 2008, a major database corruption took the service down for four days because everything was tightly coupled, one failure brought everything else down with it. This incident pushed Netflix to migrate to a microservices architecture on AWS starting in 2009, a process that took about two years to complete.

### How It Works

Netflix runs over 1,000 individual microservices. Each service owns its own data therefore no shared databases. This means a failure in one service doesn't cascade into others. The key services include:

User Authentication — handles accounts, sessions, and login

Content Discovery — powers search and personalized recommendations using real-time ML models

Streaming Service — manages video delivery and adaptive bitrate streaming (adjusting quality based on your connection speed)

Each service is owned by a small team of 2–8 engineers responsible for that service's entire lifecycle which is from building to deploying to maintaining it. Netflix also built and open-sourced tools to manage the complexity at this scale: Eureka for service discovery, Zuul as the API gateway, and Hystrix for circuit breaking (preventing one failing service from taking others down).

## Why It Works for Netflix

Netflix serves hundreds of millions of users globally. Microservices let them scale only what needs scaling. So if recommendation traffic spikes, they scale that service alone without touching streaming or authentication. Independent deployment also means teams can push updates without coordinating with every other team.

# Other Companies That Use Microservices

# Amazon

### Background

Amazon began breaking apart their monolith in the early 2000s as their e-commerce platform struggled to scale. Engineers analyzed the codebase and identified units of code that served single purposes, then refactored them into independent services.

### How It Works

Amazon's services communicate only through web service APIs so there is no direct database sharing and no internal shortcuts. Separate services were built for distinct functions: the product catalog, the shopping cart, the "Buy" button, tax calculation, inventory, recommendations, and more. Each service is assigned to its own team.
Jeff Bezos famously issued an internal mandate (known as the "API Mandate") requiring that all teams expose their data and functionality only through service interfaces, and that those interfaces be designed as if external developers would use them. This enforced clean boundaries across the entire organization.
This architecture also gave birth to AWS. Amazon built the infrastructure tools to manage their own microservices, then realized other companies needed those same tools and turned them into a business.

# Uber

### Background

Uber started with a monolith and migrated to microservices during a period of hypergrowth, following the pattern of other large-scale tech companies.

### How It Works

Uber introduced an API gateway as the central entry point where all drivers and passengers connect through it. Behind the gateway, separate services handle distinct functions:

Passenger Management — user profiles, ride history, payments

Driver Management — driver onboarding, location tracking, ratings

Trip Management — matching, routing, and trip lifecycle

Billing — fare calculation, payment processing, receipts

Notifications — push notifications, SMS, email alerts

If Uber needs to update how fares are calculated, only the Billing service is redeployed and nothing else is touched. The ride-matching service scales dynamically based on real-time demand metrics. Tasks like sending notifications run asynchronously in background queues so they don't slow down the core ride experience.

# Companies That Returned to Monolithic Architecture

# Amazon Prime Video (2023)

In 2023, Prime Video's engineering team published a detailed case study about their video quality monitoring tool. This was a system that analyzed every user's stream in real time to detect glitches. It was originally built on microservices, but the architecture created a bottleneck: passing video frames between services was too slow and too expensive. Rather than patch individual components, they rebuilt the entire tool as a monolith. The result was a 90% reduction in their monthly AWS infrastructure costs.
The irony is notable that Amazon pioneered microservices, yet one of their own teams publicly demonstrated that the approach isn't universally correct.

# Segment

Segment (a data pipeline company acquired by Twilio for $3.2 billion) went through the full cycle: started with a monolith, migrated to microservices to solve fault isolation problems, then migrated back to a monolith when the costs outweighed the benefits.
The turning point was a period of hypergrowth where they added over 50 new integrations to their platform in a short time. Deploying updates across dozens of microservices simultaneously became unmanageable. They lacked the tooling to coordinate bulk deployments. Developer productivity collapsed under the operational overhead. Moving back to a monolith restored their ability to ship quickly.
As their engineer Alexandra Noonan noted: microservices used without the right organizational maturity and tooling don't solve problems but instead they multiply them.

# Conclusion
Microservices work exceptionally well at Netflix, Amazon, and Uber because they have large teams, mature tooling, and organizational structures built around service ownership. The companies that reverted like Prime Video and Segment didn't fail because microservices are bad. They failed because the architecture was applied to problems that didn't warrant the complexity. The lesson from both sides is the same: architecture should follow scale, not precede it.
