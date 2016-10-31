[Aosabooks](http://aosabook.org/en/index.html)

[Scalable Web Architecture and Distributed Systems](http://aosabook.org/en/distsys.html)

## Principles of Web Distributed Systems Design

Connecting users with remote resources via the internet. Scalable means the resources or access to those resources are distributed across multiple servers.

- Availability: uptime of a website is critical to the reputation and functionality of many companies. Designing systems to be constantly available and resilient to failure is a business and technology requirement. Requires careful consideration of redundancy for key components, rapid recovery, and graceful degradation when problems occur.
- Performance: Speed of a website affects usage and user satisfaction, search engine rankings, revenue, and retention. Optimize for fast response and low latency.
- Reliability: Request for data will consistently return the same data. In the event data changes or is updated, that same request should return new data. Users need to know if something is written to system, it will persist and be in future retrievals.
- Scalability: Increase capacity to handle greater loads. Additional traffic, storage capacity, more transactions per second.
- Manageability: Designing a system that is easy to operate is another important consideration. Maintenance needs the ease of diagnosing and understanding problems when they occur, and ease of making updates, and how system is easy to operate
- Cost: Includes hardware and software costs. Amount of developer time, operational effort to run the system, and amount of training required. This is the total cost of ownership.

The principles above are the basis for decisions when designing an architecture, but they can conflict with each other. Adding more servers increase capacity at the cost of manageability and price of servers.

## The Basics



