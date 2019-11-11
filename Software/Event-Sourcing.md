## Background
- like version control for your customer's data
- like an accounting ledger for your customer's data
- powerful, but "do it in the small" for specific problems where you need it

Pros:
- it is a perfect audit log
- can atomically update the state of a domain object accross services without 2PC
- can reverse dependencies between services (like any event-driven architecture)
- new code can be tested by replaying the event log

Cons:
- adds development complexity, trivial stuff like serialisation can become 30%+ of your development cost
- adds conceptual complexity, must deal with eventual consistency
- difficult to debug the current state of the system, you can only observe the flow of events

### Terminology
- reactors - read events and take actions like interacting with external systems or emitting new events
- projectors - read events and update read models

### Benefits
- real-time collaboration, undo/time-traveling, history/audit logging, etc all come for free.
- clean integration with react/redux, reducers are very similar to 

### Examples
- https://github.com/nicolodavis/boardgame.io

### Articles
- Simple overview: https://kickstarter.engineering/event-sourcing-made-simple-4a2625113224
- More detailed overview: https://www.martinfowler.com/eaaDev/EventSourcing.html
- Why you might use event sourcing: https://microservices.io/patterns/data/event-sourcing.html
- Limitations of event sourcing: https://medium.com/@hugo.oliveira.rocha/what-they-dont-tell-you-about-event-sourcing-6afc23c69e9a
- Makes the interesting point redux is event sourcing done on the client: https://news.ycombinator.com/item?id=17061019

### Books
- Tangential, but covers various messaging patterns and helps provide context: https://www.amazon.com/Enterprise-Integration-Patterns-Designing-Deploying/dp/0321200683
- Tangential, but DDD naturally leads to having domain events and event sourcing: https://www.amazon.com/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215

### Talks
- Greg Young - A Decade of DDD, CQRS, Event Sourcing - https://www.youtube.com/watch?v=LDW0QWie21s
- Martin Fowler - The Many Meanings of Event-Driven Architecture - https://www.youtube.com/watch?v=STKCRSUsyP0
- Phillipa Avery and Robert Reta - Scaling Event Sourcing for Netflix Downloads - https://www.youtube.com/watch?v=rsSld8NycCU

### Podcasts
- https://vaughnvernon.co/
