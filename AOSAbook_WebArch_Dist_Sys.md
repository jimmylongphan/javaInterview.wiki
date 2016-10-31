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

Factors central to all large web applications:
1. services
2. redundancy
3. partitions
4. handling failure

### Example :Image Hosting Application

Hosting and delivering lots of images have challenges in architecture that address cost-effective, highly available, and has low latency.

This system has users that upload their images to a central server and the images can be requested via web link or API such as Flickr or Picasa. This application has two components:

1. ability to upload an image to the server
2. ability to query for an image

We want upload to be efficient, but care most about fast delivery. Similar to a Content Delivery Network (CDN) edge server. CDN uses an edge server to store content in many locations so content is geographically closer to the users resulting in faster performance.
- No limit to number of images stored so storage scalability needs to be considered
- low latency for image downloads
- If the user uploads an image, the image is always there (data reliability)
- System should be easy to maintain
- Since image hosting doesn't have high profit margins, the system needs to be cost-effective

~[imagehosting1](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/imageHosting1.jpg)

In this example, the system must be fast, data is reliable and all highly scalable. A small version can easily be hosted on a single server.

### Services

Decouple functionality and think about each part of the system as its own service with a clearly defined interface. Service-Oriented-Architecture (SOA) has services with each its own distinct functional context. Any interaction outside of this context is through an abstract interface such as an API.

Deconstructing a system into services decouples the operation of those pieces from one another. This abstraction establishes clear relationships between the service, environment, and the consumers. This also helps isolate problems and allows each piece to scale independently of one another. It is similar to object-oriented design for programming.

Current system uploads and retrieves images on the same server, but they should be broken into 2 separate services to scale.

If the service is in heavy use, we will see that writes will impact the time for reads because they are competing for shared resources. IP networks design 3:1 down/up load speeds. Read files will be read form cache and writes will have to go to disk eventually. Even if everything is in memory or SSDs, database writes are always slow than reads.

Web servers like Apache or lighttpd has an upper limit on simultaneous connections (500) and writes may take up most of them. Reads can be asynchronous or use optimizations such as gzip or chunked transfer encoding. Web server can server reads faster and switch clients quickly and has more RPS and can support more than the max limit (500). Common to have several thousand reads requests per second. Writes need an open connection for the duration of the upload and as a result, the server can only handle at most 500 write requests per second.

![imageHosting2](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/imageHosting2.png)

Planning for the bottleneck makes a good case for splitting reads and writes into their own services. Allows us to scale each independently and clarify the actions at each point. Easier to troubleshoot and scale problems like slow reads.

An advantage is that we are able to solve problems independently of one another. Can optimize each separate such as queuing requests or caching images. CDNs also implement their systems to have two different endpoints.

Flickr solves read/write issue by distributing users across different shards such that each shard only handles a set number of users.  When users increase, more shards are added. Flickr assumes equal usage across users. In the previous example, an outage in the write system affects all writes. For Flickr an outage in a shard only affects those sharded users. In the first example, operations affect the whole dataset such as including new metadata. In Flickrs case, all shards will need to be updated to support new metadata.

There is no correct answer for systems. Determine the system needs such as reads, writes, concurrency, queries, benchmark them and understand how the system will fail.

### Redundancy

If there is only one copy of a file stored on a server, then losing that server loses taht file. Losing data is a bad thing and to handle that is to create redundant copies.

This also applies to services. If a core piece of functionality, having multiple copies ensure against failure of a single node. Redundancy removes single points of failure and provides backup in a crisis. If a service fails, then the system can failover to the other copy.

Shared-nothing architecture: each node is able to operate independently of one another and no central brain manages the state of other nodes. Helps with scalability because new nodes can be added without conditions. Since there is no single point of failure, it is more resilient to failure.

In the image server application, all images would have redundant copies on other hardware such as locations. The services will be redundant in case of catastrophe.

![imageHosting3](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/imageHosting3.png)

### Partitions

