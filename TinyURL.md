[Create a TinyURL] (http://blog.gainlo.co/index.php/2016/03/08/system-design-interview-question-create-tinyurl-system/)

## Question

TinyURL is a URL shortening service, a web service that provides short aliases for redirection of long URLs. 
Can start with http://blog.gainlo.co/index/asdfbasdfsadf and TinyURL creates an alias with http://tinyurl.com/j7ve586. If you click the alias, it will redirect you to the original URL.

## High-level idea

Each long URL and alias is a key-value pair. This is related to a hash. 
F(URL) = alias
1. Each URL can only be mapped to a unique alias
2. Each alias can be mapped back to a unique URL easily

This second condition is core of the run time. The system looks up the alias and redirects the original URL.

## Basic solution

http://tinyurl.com/<alias_hash> and alias_hash is a fixed length string
If the length is 7 containing [A-Z, a-z, 0-9], we can serve 62^7 = 3500 billion URLs.  There currently exists only 644 million URLS.

Store all the mappings in a single database. Use the alias_hash as the ID of each mapping, which is generated as a random string of length 7.

We store <alias_hash, original URL>.  When a user inputs a long URL, then system creates a random 7-character string as the ID/alias_hash and we insert into the database.

At runtime, when someone visits the http://tinyurl.com/abcd123, we look up the ID and redirect to the original long URL.

## Performance vs Flexibility

1. Use an (GUID) Globally Unique Identifier as the entry ID. If we use the random string or hash, there may be performance sacrifice if we are inserting millions of records. Since the IDs are not sequential, the database needs to look at the correct page for this ID.
2. If we use an incremental ID, insertion is faster because it will go to the last page.

To optimize incremental IDs, every time a new URL is inserted, we increment the ID by 1 for a new entry. But will will need a another hash function that maps the integer ID to a 7 character string because we return the 7 character string to the user. If we treat each 7-char string as base 62 numeric, the mappings should be easy.

Using incremental IDs will make mappings less flexible. If the system allows users to set custom short URL, using GUID is easier because we can calculate the hash as the entry ID.

Instead of using random generator for hash, we use crc32, sha-1, md5sum.

## Cost

Insertion and query are covered above with GUID or incremental ID.

Each entry is <hash, long URL> where ID is 7-char string. Assuming max URL is 2083 characters, then each entry needs at most 7 * 4 bytes + 2083 * 4 bytes = 8.4KB.
A million mappings will need 8.4G storage.

Database index is a structure that speeds up retrieval at the cost of additional writes and storage space. Can locate data because it does not need to scan every row.
If we store other information such as user id, dates, then we will need much more storage. 

# Multiple machines

How to store hash mappings across multiple machines. Distributed key-value store can be complicated. Amazon has a distributed key-value store with Dynamo.

Distributed key-value stores need a lookup algorithm that allows you to find the corresponding machine for a given lookup key. 
Database sharding: If the alias is "abcd123", then the system knows which machine stores the database for that entry.

Can use machines to act as proxy. They can dispatch requests to the backend databases based on the lookup key. The databases will store the entries. The proxy can use a hash(key) % 1024 to divide mappings by 1024 stores.

 - Replication: Data stores can crash, we can use replication for databases. But how many replicas and how to recover fast and how to keep read/write consistent?
 - Resharding: If we scale to another level, then original sharding may not work well. May need a new hash algorithm to reshard the system.
 - Concurrency: There can be multiple users inserting the same URL or editing the same alias at the same time. With a single machine, you can control this with a lock. But if we use multiple machines, then things are more complicated.

## Summary

Not complicated at first, but scaling issues reveal follow-up problems. 
What is important is the high-level idea of how to solve the problem. We don't mention things like Redis, MemCache, or RebornDb.