[Scalability for Dummies 1 Clones](http://www.lecloud.net/post/7295452622/scalability-for-dummies-part-1-clones)

Every server contains exactly the same codebase and does not store any user-related data, like sessions or profile pictures, on local disc or memory. 
Sessions need to be stored in a centralized data store which is accessible to all your application servers. It can be an external database or an external persistent cache, like Redis. An external persistent cache will have better performance than an external database. By external I mean that the data store does not reside on the application servers. Instead, it is somewhere in or near the data center of your application servers. 
How can you make sure that a code change is sent to all your servers without one server still serving old code? This tricky problem is fortunately already solved by the great tool Capistrano

[Scalability for Dummies 2 Database](http://www.lecloud.net/post/7994751381/scalability-for-dummies-part-2-database)

1. MySQL: master-slave replication, upgrade your master server by adding RAM, RAM and more RAM
2. NoSQL database like MongoDB or CouchDB:  let your app do the dataset-joins, introduce a cache.

[Scalability for Dummies 3 Cache](http://www.lecloud.net/post/9246290032/scalability-for-dummies-part-3-cache)
 “cache”  in-memory caches like Memcached or Redis. Please never do file-based caching.
A cache is a simple key-value store and it should reside as a buffering layer between your application and your data storage.

1. Cached Database Queries
Whenever you do a query to your database, you store the result dataset in cache. A hashed version of your query is the cache key. Main issue is the expiration
When one piece of data changes (for example a table cell) you need to delete all cached queries 
2. Cached Objects
Let your class assemble a dataset from your database and then store the complete instance of the class or the assembed dataset in the cache. When an update comes in, you load this object from cache and update it. Allows you to easily get rid of the object whenever something did change

3. objects to cache:

- user sessions (never use the database!)
- fully rendered blog articles
- activity streams
- user<->friend relationships 


[Scalability for Dummies 4 Asynchronism](http://www.lecloud.net/post/9699762917/scalability-for-dummies-part-4-asynchronism)

1. Referring to a web app this means doing the time-consuming work in advance and serving the finished work with a low request time. Turn dynamic content into static content. Script which is called every hour by a cronjob

2. Sometimes customers has special requests.
A user comes to your website and starts a very computing intensive task which would take several minutes to finish. So the frontend of your website sends a job onto a job queue and immediately signals back to the user: your job is in work, please continue to the browse the page. The job queue is constantly checked by a bunch of workers for new jobs. If there is a new job then the worker does the job and after some minutes sends a signal that the job was done. The frontend, which constantly checks for new “job is done” - signals, sees that the job was done and informs the user about it.

RabbitMQ is one of many systems which help to implement async processing. You could also use ActiveMQ or a simple Redis list. The basic idea is to have a queue of tasks or jobs that a worker can process. 