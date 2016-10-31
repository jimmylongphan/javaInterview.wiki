[Introduction to Architecting Systems for Scale] (http://lethain.com/introduction-to-architecting-systems-for-scale/)

## Load Balancing: Scalability & Redundancy

Load balancing achieved by both horizontal scaling and redundancy

1. Horizontal scaling: where systems increases capacity linearly by adding hardware. Adding machines can double or increase capacity by an amount.
2. Redundancy: Not disrupted by loss of a server. Losing server just means the capacity is decreased.

![load_balance](https://github.com/jimmylongphan/javaInterview/blob/master/images/intro_architect/load_balance.png)

Load balancing is the process of spreading requests across multiple resources according to some metric

- random
- round-robin
- weighted
- current status: available, not responding, error

Loads need to be balanced between user requests and web servers, but need to be balanced at every stage to achieve full scalability and redundancy for the system.

1. User to web servers
2. Web servers to platform layer
3. platform layer to database

## Smart Clients

Adding load-balancing to database (cache, service) is attractive to the developer. Smart clients are a software solution.
It is a client which takes a pool of service hosts and balances load across them, detects downed hosts and avoids sending requests their way.

## Hardware load balancers

Most expensive solution is a dedicated hardware load balancer such as Citrix NetScaler and are hard to configure. Companies will only use them as first point of contact from user requests to infrastructure. Other mechanisms will be for load inside the network

## Software load balancers

HAProxy is an example. It runs locally on boxes and each service has a local bound port. Platform can be 9000 and database read be 9001 and database write at 9002. HAProxy manages healthchecks and manages machines in the configuration and balances across all machines in the pool. 

## Caching

Helps use the resources re already have. Caching involves

1. precalculating results such as visits for a domain in a day
2. pre-generating expensive indexes
3. storing copies of frequently accessed data in a faster backend such as Redis or Memcache

Important earlier in the development process than load-balancing. Helps design where you know the access patterns and that performance is not important after adding Cache. For example, applications that optimize their Cassandra may not cleanly add caching when needed.

## Application versus database caching

Two approaches to caching

1. application caching
2. database caching

![app_cache](https://github.com/jimmylongphan/javaInterview/blob/master/images/intro_architect/app_cache.png)

Application caching requires explicit integration in the application code. Code will check if value is in the cache, else retrieve it from database. Then write into cache, or Least Recently Used Algorithm. 

    key = "user.%s" % user_id
    user_blob = memcache.get(key)
    if user_blob is None:
        user = mysql.query("SELECT * FROM users WHERE user_id=\"%s\"", user_id)
        if user:
            memcache.set(key, json.dumps(user))
        return user
    else:
        return json.loads(user_blob)

Database caching
![database_cache](https://github.com/jimmylongphan/javaInterview/blob/master/images/intro_architect/database_cache.png)

Database by default has some caching. It can be tweaked to increase performance. One example is creating your indexes. A benefit is that the code is faster without having to write specific code changes. An example is a configuration for Cassandra row caches.

## In Memory caches

Most potent in performance where all of data is in memory. Memcached and Redis are examples. A downside is that there is much less RAM than disk space. Only keep hot subset of data in memory cache. LRU (least recently used) works by evicting less used data in preference of newer data.

## Content Distribution Networks

![cdn](https://github.com/jimmylongphan/javaInterview/blob/master/images/intro_architect/cdn.png)

Good for serving static media. CDN will provide geographic distribution for static media so application servers will handle dynamic pages. A benefit is that static pages will load quicker without straining the app servers.

In a CDN, a requests will ask CDN for static media, the CDN will serve that content if it is locally available. If it is not available, then CDN will query servers for the file and cache it locally, then serve to the user. (read-through cache)

If we do not have a CDN yet, we can make the transition easier by serving static media in a separate domain (static.example.com) using a lightweight HTTP server like Nginx. Then cut over from DNS to CDN servers at a later date.

## Cache Invalidation

Need to maintain consistency between caches and source of truth (database). If it is a single datacenter, it is straightforward. At a high level, each time a value changes

1. Write the new value into the cache (write-through cache). This is preferable because reduces load on backend database.
2. Delete the current value from the cache and allow read-through cache to populate it later.

Invalidation becomes more challenging for scenarios with fuzzy queries such as cache in front of SOLR search engine, or modifying unknown number of elements. This scenario means you have to fully rely on database caching and add expirations to cached data. 

## Off-line processing

Some operations have a long latency such as propagating social graph or it needs to be periodic such as daily rollups

## Message Queues

For processing you want to perform inline with a request but is too slow, then use a message queue. They allow the web applications to quickly publish messages to a queue and have consumer processes perform the processing outside the scope and timeline of the client request.

Dividing the work between off-line work handled by a consumer and in-line work done by the web application depends entirely on the interface to users.

1. Perform no work in the consumer and inform user that the task will occur offline through a polling mechanism. Such as provisioning virtual machines.
2. Perform work in-line to appear to the user that a task is completed but finish afterwards. An example is updating a Twitter users timeline, but their followers timeline later.

![message_queue](https://github.com/jimmylongphan/javaInterview/blob/master/images/intro_architect/message_queue.png)

Message queues allow you to create a separate machine pool to perform off-line processing rather than burden web application servers. Allows you to target increases in resources to your current performance or throughput bottleneck rather than uniformly increasing resources across bottleneck and non-bottleneck systems.

## Scheduling periodic tasks

Large systems require daily or hourly tasks, but it still a problem. You could use cronjobs to publish messages to a consumer. This means the cron is responsible for scheduling rather than processing.

Examples are Python Celery, cronjobs in a Puppet config.

## Map-Reduce

Dealing with large quantity of data. Support map-reduce using Hadoop, Hive, HBase.

![map_reduce](https://github.com/jimmylongphan/javaInterview/blob/master/images/intro_architect/map_reduce.png)

Adding a map-reduce layer makes it possible to perform data and/or processing intensive operations in a reasonable amount of time. Examples are calculating users in a social graph or generating analytics reports.

For small systems, you can use adhoc queries on a SQL database, but will not scale up once data stored or writes requires sharding and requiring dedicated slaves for queries. Better to design the system for large quantities of data.

## Platform layer

Most applications start with web application communicating with a database. Add platform layer where web applications talk to platform layer and then those communicate to database.

![platform_layer](https://github.com/jimmylongphan/javaInterview/blob/master/images/intro_architect/platform_layer.png)

Separating the platform and web application allow you to scale pieces independently. If we add new API, can add new platform servers without affecting web application tier. Specialing the servers role opens up a level of configuration optimization. Database machines have high I/O load and benefit from solid state drives. Application servers do not read desk as often so they can benefit with more CPU.

Adding a platform layer can be a way to reuse infrastructure for multiple products or interfaces without writing too much redundant code dealing with caches and databases.

Platform layers make it easier to scale. Exposes product-agnostic interface which masks implementation details. Allows independent teams to develop utilizing the platform capabilities and another optimizing the platform.

