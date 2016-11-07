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

### Example: Image Hosting Application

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

![imagehosting1](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/imageHosting1.jpg)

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

Large data sets may be unable to fit on a single server. An operation requires too many resources, diminishing performance. We can scale vertically or horizontally.

Vertically means adding more resources to a single server. This means adding more hard dries to a single server or a better CPU. Vertical means the single resource can handle more on its own.

Horizontal scaling means adding more nodes. Adding another server or splitting the load across nodes for scaling. This should be design from the beginning to avoid cumbersome separation later on.

- Break services into partitions or shards
- Partitions can be distributed such that each logical set is separate such as location or different types of users.

A single file server can be replaced by multiple file servers each with is own unique set of images. As disks become full, add more nodes. The design requires a scheme that maps an image to a specific server such as hashing the image name. Or an image can be assigned an incremental ID, then the retrieval only needs to look at the servers that are mapped to those IDs.

![imageHosting4](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/imageHosting4.png)

Data locality: the closer the data to the operation, the better the performance of the system. Problematic to have data spread across multiple servers. Fetching information across the network is costly.

Inconsistency: Different services reading and writing from a shared resource, potentially there is another race condition. If a read happens before an update, then the data is inconsistent. If a user changes the name of an image and another user requests the image, they may not get the latest image name.

Partitioning allows each problem to be split by data, load, usage patterns, into manageable chunks. There are risks but they can be mitigated and handling failures.

### The building blocks of fast and scalable data access

LAMP stack applications
![simpleWeb](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/simpleWeb.png)

As web applications grow, there are two challenges

1. Scaling access to the app server
2. Scaling access to the database

App server is typically minimized and often shared-nothing architecture. This makes the app server horizontally scalable. The heavy lifting is pushed down the stack to the database server and supporting services. Real scaling occurs here.

![overSimpleWeb](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/overSimpleWeb.png)

Problems with data

1. scability of storage
2. fast access to data

For example, you have many TB of data and want to allow users to access small portions of random data. 

![accessingData](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/accessingData.png)

This is challenging  because it is costly to load TBs of data into memory because of disk I/O. Reading from disk is slower than memory. Memory is 6x for sequential reads and 100000x for random reads. Even with unique IDs, finding out where to get the data can be an arduous task. 

Options that make access to data easier:

1. Caches
2. Proxies
3. Indexes
3. Load Balancers

### Caches

Cache take advantage of the locality of reference principle: recently requested data is likely to be requested again. Used in hardware, OS, web browsers, web applications, etc. A cache is short-term memory; limited space, but is faster than original source, and recent. Caches exist at all levels in architecture, but found closer to front end.

The image below shows adding a cache on the request layer node.

![cache](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/cache.png)

Placing a cache on the request layer node enables local storage of response data. Each time a request is made, the node returns local cache data if it exists. If it is not in the ache, the node will query the data from disk. Cache on the request node can be on its own memory or disk. This is still faster than going over the network.

![multipleCaches](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/multipleCaches.png)

If the request layer is expanded to multiple nodes, each nodes can have its own cache. If the load balancer goes to different nodes for each request, the cache will miss. 

### Global Cache

All the nodes use the same single cache space. Add a server or file store that is faster than the original store and is accessible by all request layer nodes. Each request node will query the cache first. A drawback is that the global cache may be overwhelmed. 

Two types of global cache:

1. Cache itself will retrieve data from data store
2. Request nodes will retrieve data from data store and update cache

![globalCache1](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/globalCache1.png)
![globalCache2](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/globalCache2.png)

Majority of applications use type 1. Some cases use type 2 such as the cache is used for very large files, or cache misses will overwhelm the cache. Another case is where the data is static and do not need to be evicted. 

### Distributed Cache

Each node owns its own part of cached data. An example is a fridge, cupboards, and lunch box to store your food. Cache is divided using a hashing function so a request node will know where to look for data. Each node has a piece of the cache and can request the data from the cache of another node before going to the data store. Adding nodes can increase cache space.

A disadvantage is when a node is missing. This can be remedied by adding copies of the data on different nodes, but this can get complicated when we start adding and removing nodes. This makes it harder for horizontal scaling. Even if cache misses, nodes can still reach the data store.

![distributedCaching](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/distributedCaching.png)

Caches makes things faster for more requests but at the cost of storage space. Memory cache is usually more expensive than disk.

Memcached is popular open source and works as both local and distributed cache. It is basically an in-memory key value store optimized for data storage and fast lookups O(1).

Facebook uses $GLOBALS and APC caching at the language level helps function calls and results faster. Facebook global cache is scalable such as one function call accessing the cache could make many requests in parallel for data stored on different Memcached servers. Allows higher performance and keep a central place for the data store.

### Proxies

A proxy server is an intermediate piece of hardware/software that receives requests from clients and relays them to the backend servers. Used to filter requests, log requests, and transform requests.

![proxies](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/proxies.png)

Collapsed forwarding
Helpful when coordinating requests from multiple servers, providing opportunities to optimize request traffic from a system-wide perspective. One way to use proxy to speed up data access is to collapse the same requests together into one request, return a single result, and return to clients. 

If there is a request across several nodes and that data is not in the cache, the proxy and collapse all of those requests into one and so we only need one request from disk. There may be a slight delay for individual requests while collapsing, but this will improve performance for high loads, if that same data is requested over and over. Instead of a cache, we optimize the requests to the data store.

In a LAN proxy, the clients do not need their own IPs to connect to the internet, the LAN will collapse the calls from the clients for the same content. 

![collapseRequests](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/collapseRequests.png)

Another way to use a proxy is to collapse requests for data that are spatially close together in the data store. An example is if nodes requests for partB1 and partB2. The proxy can collapse those requests into one and then query the data store. This helps when randomly accessing across TBs of data. Batching requests helps when there is limited caching.

![collapseRequestsSpatial](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/collapseRequestsSpatial.png)

Proxies and caches can be used together, but it is better to put cache in front of the proxy because the cache is serving from memory. If cache is behind the server, this will add latency to requests.

Examples of proxies are Squid and Varnish. They offer optimizations for client-server communication. Can be used as reverse proxy at the web server to improve performance.

### Indexes

Using an index to access data is good for optimizing data access for databases. Index trade off increase storage overhead and writes, but have faster reads. A use case if having data sets in TB but the payloads are in KB. Finding the small payload over a large data is challenging to do quickly. The large data set can be spread over several devices.

![indexes](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/indexes.jpg)

Can be used like a table of contents that directs you to the location where your data lives. An example is looking for a part of data B and the index is sorted by data type A, B, and C. The index will tell you the location of data B. Then you can seek to B location and get the part.

Indexes are stored in memory or local to the incoming request. Berkely DBs (BDBs) and tree-like data structures are commonly used to store data in ordered lists, ideal for access with an index.

Often there are many layers of indexes that serve as a map, moving you from one location to the next until you reach the specific piece of data

![multipleIndexes](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/multipleIndexes.jpg)

Can create several different views of the same data. For large data sets, this defines different filters without resorting to creating additional copies of the data.

Imagine using a image hosting system to store images of book pages. Clients can query the text in the images. All the book images take many servers to store the files and finding one page is involving. First inverse indexes to query for arbitrary words and word tuples need to be accessible. There is the challenge of navigating to the exact page in the book, retrieving the right images for the results.

Inverted Index example

    Words                                Books
    being awesome                        B, C, D
    always                               C
    believe                              B

An intermediate index would contain words, location, and information on Book B. The nested architecture uses less space than if all info is in one index.

Example is Google Books, 100,000,000 books and each book is 10 pages with 250 words per page. An index containing each word once is over a terabyte of storage. This shows that indexes for tuples, locations, and counts can add up quickly.

Creating intermediate indexes and representing the data in smaller sections makes big data problems more manageable. Data can be spread and still accessed quickly. Used by modern search engines.

### Load Balancers

Role is to distribute load across a set of nodes responsible for servicing requests. Allows multiple nodes to service the same function in the system. Their purpose is to handle a lot of simultaneous connections and route those connections to the request nodes. Allows the system to scale more requests by adding more nodes.

![loadBalancer](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/loadBalancer.png)

Different algorithms: random, round robin, criteria such as memory or CPU utilization. Can be implemented as software or hardware appliances.

In a distributed system, load balancers are found at the front of the system, such that all incoming requests are routed accordingly. In a complex system, the request can also be routed to other load balancers.

Similar to proxies, load balancers can route a request depending on the type of request. 

A challenge is managing user-session specific data. In e-commerce, if you only have one client, it is easy to process the flow of an order. If the user is routed to one node for a session, then another node on their next visit, there can be inconsistencies. Make the sessions sticky so the user is always routed to the same node, but it is hard to handle failover if the node fails.

If a system only has a couple of nodes, using round robin DNS makes sense because load balancers can be expensive. Larger systems may have scheduling, load-balancing algorithms such as random, round robin, CPU, and memory utilization. All of these algorithsm allow traffic and requests to be distributed and reliability failover.

Diagnosing problems can be difficult. In high load situations, load balancers may remove nodes that are not responsive, but this will increase the load for the remaining nodes. Extensive monitoring is important because the overall throughput is decreases, but the nodes are overloaded.

Load balancers allow you to expand a system capacity and are essential in system architecture. Can test the health of a node and remove it if it is unresponsive. Takes advantage of the distributed nodes in the system.

### Queues

Need effective management of writes. Complex systems can take non-deterministic times on writes. Data may be written on different servers or indexes or system is under high load. For tasks that may take a long time, achieving performance requires the ability to have asynnchrony in the system such as with queues.

![synchronousRequest](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/synchronousRequest.png)

For example, a system where each client requests a task to be serviced. Each client sends requests to the server and the server completes and returns the results. When the server is under load, responses can take longer and the clients have to wait in a synchronous request.

If the client is waiting, it is not working until it receives results. With load balancing, it is still difficult to ensure fair distribution of work. If the server fails, the clients also fail. Solving this requires the abstraction between the client's request and the actual work performed on it.

![queues](https://github.com/jimmylongphan/javaInterview/blob/master/images/aosabook_matsudaira/queues.png)

A task comes in, added to the queue, and then workers pick up the next task when they have capacity. Tasks can be writes to database or generating thumbnails. When clients submit tasks, they no longer wait but receive the acknowledgement that it was received. The acknowledgment can be used to reference the results.

Queues enable clients to work in an asynchronous manner, providing strategic abstraction of a client's request and its response. 

- In synchronous system, no difference between request and reply and cannot be handled separately. 
- In asynchronous system, client requests a task, the service acknowledges the task, then client can check the status of the task, and request results once it is completed. While the client is waiting, it can perform other work. This is how queues and messages are used in distributed systems.

Queues provide some protection from service outages and failures. It is easy to have queues retry requests that failed. It is more preferable to have a queue that has quality of service guarantee than expose clients to outages.

Queues are fundamental in managing distributed communication between different parts of any large-scale distributed system, and there are ways to implement them. Examples are RabbitMQ, ActiveMQ, Zookeeper, and Redis.

## Conclusion

Designing efficient systems with fast access to lots of data is exiting and there are tools to enable applications. There will be more innovation in this space.
