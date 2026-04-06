# EDA Foundations

## 1.  Core EDA Concepts
    1. Events vs Command vs Queries
      a. Command : Request for action, state change, single/ specific destination, can be reversed if any rule breaks, createOrder
      b. Queries : Request for data, no state change, single/ specific destination, read only not a point for revesing, getItemDetail
      c. Event : Statement of Fact, indicates state change, broadcast/ anonymous destinations, past tense, already happened so can not be rejected, orderCreated.
    
    2. Event Producers vs COnsumers 
      a. Producers / Emiter/ Source/ Publisher : Detects a state change and publishes the event to event bus so that it can be asynchronously processed later by a consumer.
      b. Consumer / Sink/ Subscriber : Listens to the event bus and performs actions on retrieving the event.
      c. Broaker : An intermediary between the producers and consumers, message broaker or event mesh routes messages between them and is responsible for scalibility, reliability and loose coupling.

    3. Event Sourcing
      a. A pattern where state changes are stored as an immutable sequesnce of events rather than just the final state
      b. Increase reliability to 100%, helps in state reconstruction, can help in audits.

    4. CQRS Pattern
    5. Eventual Consistency
