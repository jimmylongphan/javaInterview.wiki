TODO questions
- alien dictionary leetcode 269
- test justification leetcode 68
- boggle game leetcode 212
- meetings - variation (no overlap) - we can first merge intervals, then the leftover is the no overlap. We can simply loop over the merged meetings, and the idle meetings will be the (currentInterval endTime, nextInterval startTime).
- merge intervals - leetcode 56 sorted list
- minimum cost???
- design
- database
- [15 puzzle](https://en.wikipedia.org/wiki/15_puzzle) https://en.wikipedia.org/wiki/15_puzzle Onsite, the first round, achieve a sliding game, that is, before a child playing the kind of squares, squares, a total of eight blocks, from 1-8, a vacant block and then disrupted by SLIDE after reduction, the question should be extended to N grids, the first to achieve this game and then for an arbitrary BOARD
[puzzle solution](http://codehackersblog.blogspot.com/2015/07/sliding-puzzle-game-in-java.html)
- 1. mincost of flight from start to end if allowed at most k connections this question on the best of it with BFS, visited dot recording mincost do pruning. If space is limited on the use of iterative deepening search. 
The first question is the standard bellman ford shortest path algorithm ah.
This algorithm is dp, and its nature is the i-th iteration find the length of the shortest of i or less. It is entirely subject requirements
- google reader
- home high freqeuncy problem
- low frequency problem
- nested iterator
- slide game - very hard???
- NFA to DFA transformation
- Hilbert's curve
- Design Airbnb translation system
- rectangles intersect


[Airbnb AWS] (https://aws.amazon.com/solutions/case-studies/airbnb/)

[Airbnb Data Infrastructure] (http://www.slideshare.net/InfoQ/data-infrastructure-at-airbnb)

http://www.slideshare.net/search/slideshow?searchfrom=header&q=airbnb+search+architecture%3A+presented+by+maxim+charkov%2C+airbnb&ud=any&ft=all&lang=**&sort=

https://www.infoq.com/presentations/airbnb-data-infrastructure

Apache Mesos 
- Chronos
- Marathon
- Storm
Distributed computing platform or a distributed operating system. Master/slave architecture. One master is elected and slaves handled by ZooKeeper. Other slaves can become masters. 
Master
- Manages resources
- Acts a sa go-between for slaves and frameworks
- libprocess
  - components communicate
- master
  - offers slaves resoruces
  - central station for cluster
- slave
  - most of the work. configured with a resource policy
  - slaves execute tasks, submitted by frameworks
  - task resource limits enforced with cgroups, if they exceed memory limit, they will be killed
  - slaves can be restarted without killing tasks
- framework
  - applications that run on Mesos
  - Example is Hadoop
  - decide if resources are sufficient before launching a task
  - once tasks are launched, frameworks must wait for status updates and monitor the state of tasks
  - saves state in ZooKeeper
  - Marathon can pre-empt other frameworks such as Hadoop
- Frameworks
  1. Hadoop - batch processing
  2. Storm - stream processing
  3. Chronos - task scheduling
  4. Marathon or Aurora - long running services

Chronos - created by AirBnb
Task scheduler that runs on Mesos. Distributed cron on Mesos. Can schedule tasks or intervals. 

Apache Aurora - created by Twitter
Service framework and for running long services. Web servers that serve content. API requests and response. 

Marathon - Runs services on Mesos
 - Lives at mesosphere

Mesos
- Slaves execute tasks, slaves are independent. 
- High availability
- Automated infrastructure: every machine is the same, maintenance is just starting and stopping slaves.


Airpad
- Ruby library for deploying applications on Mesos with Marathon
- Depends upon SmartStack, Airbnb's service discovery tool
    - internal discovery tool, announces services that are running
- Experiments
  1. Kafka
  2. Cassandra
  3. Presto
  4. Chronos
  5. Marathon
  6. Hadoop JobTracker
  7. Other internal tools

Lessons
- Manage state early. Replicated services such as Cassandra, Kafka, HDFS, replicated storage HDFS
- Better to over-provision than under-provision

Chef
- Ruby tool to manage configuration.
- Deploy credentials safely


[Our open source projects] (https://github.com/airbnb)

- 20 projects per page
- 6 pages


[Engineering Blog] (http://nerds.airbnb.com/)

## Growth at Scale

- Airbnb Referrals via Twitter
- Twitter Card for referral page, viewers know it is authentic
- Email, Facebook, everything else in "More" dropdown
- Facebook Messenger: prioritized option in timeline sharing
- Share individual photos of listings

## Engineering Culture

- good culture best work, bad culture soul-destroying
- Hire around problem-solving: tools help to make the best decision
- We work in tight working groups of generally 10 people or less with efficient lines of communication
- 10 teams product, 4 teams infrastructure
- Code reviews part of development
- Instead of waiting for other team's priority, you can make changes yourself and they will code review
- Negotiate trade-offs and deadlines
- Do not mess up culture, Friday meetings/presentations, nerd caves


## Partition main database

- Leveraging MySQL replication to handle data consistency. Also listed in Amazon "RDS" Read Replica Promotion
- Prefer vertical partitions by application function for spreading load and isolating failures-
- Airbnb message inboxo is 1/3 of database write. Partition it out to help with linear growth. It is an independent function, so cross-table joins can be eliminated.
- Created new replica (message-master), then attach second-tier replica
- minutes of downtown for new database promotion tradeoff with weeks of development time

### Phase one: preplanning

- Moving message inbox tables to a new database could render existing queries with cross-table joins invalid after the migration. 
- One of the architectural tenets that we are working towards at Airbnb is that services should own their own data
- move all of our relevant pipelines to consume the data exports of message-replica to ensure that we consume the newest data after the promotion.

### Phase two: the operation

1. Inform customer service team
2. deploy change for message inbox to use new database, Zookeeper handles this
3. Swap all message inbox write traffic to message master
4. Kill all old database connections
5. Verify replication caught up: newest entries in message inbox master, old message connections gone, new connections only on new message master
6. promote message master
7. Enable Multi-AZ deployment on newly promoted master
8. Once metrics good, drop irrelevant tables.

Project took 2 weeks, 7.5 minutes downtime, reduced size of database 20%.




[Belong Anywhere: A Blog post from Brian Chesky] (http://blog.airbnb.com/belong-anywhere)

## Introduction

- 2007 Started with 3 airbeds in a an apartment.
- Guests learned about coffee, tacos, and friends to hang out with.
- About home, where you belong, not just a house for rent
- Global community about belonging

## Belonging

- Villages revolutionized and people stopped trusting each other.
- Rewards from Airbnb are personal, not just financial for hosts and guests

## Meet the Belo

- Belonging is a fundamental driver of humankind
- Belo: Universal symbol of belonging
- Airbnb logo is the Belo
1. People
2. Places
3. Love
4. belonging

## Create Airbnb

- Today, travel is mass-produced and commoditized.
- Airbnb is a community of individuals, backgrounds, beliefs
- Everyone can create their own symbol under the shared banner
- Shared brand identity

## The new Airbnb

- Redesigned every single page across web and mobile.
- Platform that reflects feedback
- "Discover" section to inspire everyone and showcase all different places in the world you can belong

## One Airbnb

- Met Amol, Sebastian, Shell
- Everybody has different background, but we are connected by desire to connect 

[Talk by our CTO, Nate - How Airbnb got started and where we are now] (https://www.youtube.com/watch?v=Ya0I6oz7q9U)

Nate Blecharczyk at Startup School 2013
- 4 years to get 4 million, 5th year got 9 million
- 150k any night
- Age of 14, get paid $1000 on the internet to write programs
- Quit 7 months after first corporate job, wasn't learning.
- Craigslist - roommates with Joe
- Joe and friend they quit jobs to become entrepreneurs
- Instead of Bed & Breakfast -> Air Bed & Breakfast, 3 designers decided to stay
- Launch 2008 for SXSW, 12 people signed up for it
- Handle payments beforehand to focus on hospitality
- 3 clicks to book it, 
- Michael Siegel CEO of Justin.tv -> knew of investors
- Joe and Brian head to Justin.tv -> 
- University Cafe to meet angel investor: leaves before finish smoothie
- democratic convention in denver: 800 properties available, CNN interviews, 
- trough of sorrow - work hard but nothing you do matters
- need people who never give up
- need $1000 a week to be profitable for rent/ramen
- 600k Series C 


[Understanding the mission of our company and how far we've come] (https://medium.com/@bchesky/a-great-new-year-650331381a41#.97qsbf1lg)

- find a place to write
- tour, but stay in homes
- live in castle, or boat, treehouse, smarthouse
- a home is anywhere you belong, not just a house
- keys to the world with surprises
- Economy powered by people and sharing
- Started with 3 airbeds: now in 190 countries, except 4: Cuba, Syria, North Korea, Iran
- local economies, diplomacy on street level

