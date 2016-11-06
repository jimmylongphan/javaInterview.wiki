[Twitter part 1] (http://blog.gainlo.co/index.php/2016/02/17/system-design-interview-question-how-to-design-twitter-part-1/)

## Define the problem

Reflect real life projects and we should make things more clear and concrete. 
Compress Twitter to its MVP (minimum viable product). Only design the core features where people can follow each other and view each others feeds.

Out of scope: registration, moment, security

## High-level solution

Divide into core components: frontend/backend, offline/online logic, data modeling, how to serve feeds

1. Data modeling: use a relational database like MySQL, can define user object and feed object. Two relations are also necessary.
 - Users can follow each other
 - Each feed has an owner
2. Serve feeds: Fetch feeds from all the people you follow and render them by time

## Detail Questions

1. When users followed a lot of people, fetching and rending all of their feeds can be costly. How to improve this?
 - Twitter supports infinite scrolling, so we only fetch recent N feeds when scrolled. Then there will be questions on pagination. Also consider cache to speed things up
2. How to detect fake users?
 - Related to machine learning. Identify features like registration date, number of followers, number of feeds, and build a machine learning system to detect them
3. Can we order feed by other algorithms?
 - How can we measure the algorithm? Measure the average time users spend on Twitter or user interactions like favorite/retweet.
 - What signals to evaluate if user likes the feed? User relation to author, number of replies and retweets to this feed, number of following of the author
4. How to implement the @feature and retweet feature?
 - store a list of user IDs inside each feed. When rendering feeds, you should also include feeds that have your ID in its @ list. 
 - For retweet, do the similar thing. Inside each feed, a feed ID (pointer) is stored, which the original post 
 - Be careful when a user retweets that has been retweeted, figure out correct logic. 

## Conclusion
 
 - No standard solution for any of the questions. Many solutions are equally good or better. Solution is not the issue. Understand the approach and analyze the problem.



[Twitter part 2] (http://blog.gainlo.co/index.php/2016/02/24/system-design-interview-question-how-to-design-twitter-part-2/)

## Trending topics

 - Trending topics appear on search page and left column. Clicking a topic will direct you to all related tweets.
1. How to get trending topic candidates.
 - Get the most frequent hashtags over the last N hours.
 - Get the hottest search queries. 
 - Fetch most popular feeds and extract common words

2. How to rank those candidates.
 - Based on frequency
 - signals like reply/retweet/favorite numbers/freshness
 - many followers on topoic

## Who to follow

 - Core feature in onboarding and engagement. Suggestions about who to follow.
1. People you may know
2. Famous accounts (celebrities, brands)
 - Search user's "following graph" and get 2-3 steps from candidates
 - Use machine learning to rank 
   - Whether the other person has followed this user
   - Number of common followers
   - Overlap in information like location
 - How to scale the system for millions?
 - How to evaluate the system?
 - How to design the same feature for Facebook

## Moments

- Twitter shows you what's trending now in hashtags. This show you a list of interesting topics for different categories (news, sports, fun), get top tweets for those categories.
- Get hottest articles from news websites for the past 1-2 hours. For each article, find tweets related to it and figure out which category it belongs to. 
- Get all trending topics, get their category, show them in Moments.
1. Categorize each tweet/topic to a category (news, sports)
  - pre-define several topics and do supervised learning. Consider clustering. Text in tweets, user profiles, followers comments contain a lot of information to make the algorithm accurate
2. Generate and rank trending topics at current moment
3. Generate and rank tweets for each topic.
  - Similar to first section

## Search

- Limit to general feed search (exclude user search and advanced search), no need for crawling.
- Build indexing, ranking, and retrieval
- Twitter is more about freshness and social signals
- Give each feature/signal a weight and compute ranking score for each tweet. Rank them by score. Features include replay/retweet/favorite numbers/relevance/freshness/users popularity
- Define core metrics:
  - total number of searches per day, 
  - tweet click followed by search

## Conclusion

Features are data-driven, but we don't need to be a machine learning expert. Have high level ideas about data analysis. Have great questions, and question your solution to understand the system.


[Twitter HiredInTech] (https://www.hiredintech.com/classrooms/system-design/lesson/67)

## Statement

Design a simplified version of Twitter where people can post tweets, follow other people and favorite tweets.

1. How many users do we expect?  10 million users generating around 100 million requests per day
2. How connected are users?  Each user will be following 200 other users on average, but expect some extraordinary users with tens of thousands of followers
3. How many requests generated from producing and favoriting tweets?  Expect maximum of 10 million tweets per day and each tweet will be favorited twice on average.
  - 10 million users, 200 following.  200 * 10 = 2 billion edges
  - 10 million tweets per day * 2 = 20 million favorites
4. Only spend like 3 minutes clarifying the problem
  - 20 tweet favorites per day
  - 100M HTTP requests to the site 
  - 2 billion "follow" relations
  - Some users and tweets can generate much more traffic than others

## High-level Design

Start from the top and define the main parts of the application. Divide the architecture in 2 parts

1. Logic: handle all incoming requests to the application
2. Data Storage: use to store all the data that needs to be persisted.

### Logic

Handle requests for

1. posting new tweets 
2. following a user
3. favoriting a tweet
4. displaying data about users and tweets

First 3 operations require things to be written in a database. 4th one is reading data and returned to user, also is the most common use case based on the statement.

Describe how the user will interact with the application and design something to support interactions. There will be a profile page for each user, which shows us the latest tweets and allow older tweets. Each page will have a follow button. Also a button on top that allows logged in users to open a dialog box and write a message. Then click a button the message will be stored and appear on profile page. This description helps you and the interviewer to be on the same page.

### Handling user requests

Expected daily load is 100 million requests. This is 1150 per second. Architecture should handle at least few thousand requests per second. What is the complexity of the requests that the application receives. For example, one request could require just one simple query to the database. It could also need heavier queries to run and CPU computations by the application.

Another aspect is the technologies used for the application. Some solutions are better at concurrency and use less memory. 
 - Read up on real-life examples of setups, web frameworks, hosting services.

Vertical Scaling: If the load seems high you can scale up where you use better hardware with more CPU power. 

Horizontal Scaling: Can design architecture in a way that spreads the computations over machines and distributes the load across them. This is better for scaling. This is more resilient if a few machines go down.

Load balancer: handles initial traffic and sends requests to a set of servers running the application. 

Our application should not need high memory or CPU usage. all requests should be serviceable with code that can run on regular machines and we can use those machines in parallel.

Application logic implemented using a web framework where the apps handle HTTP requests, talks to database and renders the HTML pages by the user. (Node.js, Ruby on Rails, Angular.js, Ember.js, React.js)

Now we have a load balancer and a set of application servers running behind it. The load balancer routes requests to the servers using some predefined logic and the application servers are able to understand the requests and return the proper data back to the user’s browser.

### Storing the data

We need to store data bout users and tweets. What needs to be stored?

- user profiles with data fields
- each user has set of tweets
- users can follow other users, store these relationships
- mark favorite tweets, another relationship

1. Recording users as authors of tweets
2. Record users who favorited a tweet

Relations between data objects: users and tweets.
10 million users, each user has profile data. Tweets are 10 million per day. 115 per second. 3.65 billion tweets. 140 char. 140 * 10B = 1.4 trillion char or 2.6 TB if 2 bytes per char and no compression.

Connections between users and favorites of tweets. 2 billion connections and each connection will contain 2 IDs of users where first follows second. Store two 4-byte integer fields, 8*2B = 16B bytes or 16GB.

20M new favorites per day. A year has 7.3B. We want to store 20B objects. IDs for tweets will be 8 byte fields and users have 4 bytes. 12 * 20B = 240 GB.

Relational database for storing users, tweets, and connections between them. Expected size is 2.6 TB. 

Memcached: use a caching solution to handle incoming read requests and it stands in front of database server. When a tweet or profile is popular there will be many requests, the cache will help by storing data in them without need to hit the database. 

Database stores data on disk and will be slower than reading from memory. Memached and Redis stores data in memory is faster. We will have more control than the internal cache of databases. Harddrive speed vs RAM, CPU, and SSD. Add appropriate indexes to read queries fast, partition data in some way. 

Draw simple diagrams. Interviewer may change requirements to see how you change design. We draw whole picture and not dig too deeply unless interviewer wants you to focus on a specific aspect and go into more details.

## Low-level Issues

Within limited time, talk about solutions, computing things like expected load, storage needed, required network throughput. 

### Database schema

If you're going to use a relational database for storing all the data could you draft the tables and the relations between them? 2 tables for users and tweets

#### Table users

- ID (id)
- username (username)
- full name( first_name & last_name)
- password (password_hash & password_salt)
- data of creation and last update(created_at & updated_at)
- description (description)
- other fields

#### Table tweets

- ID (id)
- content (content)
- date of creation (created_at)
- user ID of author (user_id)

Relations between the tables

1. users create tweets - user_id in 2nd table
2. users can follow users - 
3. users favorite tweets

#### Table connections

- ID of user that follows (follower_id)
- ID of user that is followed (followee_id)
- date of creation (created_at)

#### Table favorites

- ID of user that favorited (user_id)
- ID of favorited tweet (tweet_id)
- date of creation (created_at)

Queries

- Retrieving details of a given user
- Users table has both id and username fields, want uniqueness on both because it will be used as primary keys
- Queries filter by username: want to build an index over this field to optimize times
- Fetch tweets for a user: filter tweets on user_id, build index over fields for quick queries
- Indexes are used in an internal table like keys -> for faster lookup
- Show recent tweets: Instead of all tweets, show recent 20, so filter on user_id and created_at.
- Can create another index for both <user_id, created_at>.  Put user_id first because it already has an existing index.
- For each user we want to show the users that they follow and the users that follow them. This needs table connections.     
    - follower_id is the is the filter for users followed by someone.
    - followee_id is the filter for users following someone.
    - build two indexes: follower_id and followee_id
- Favorited tweets by a user?
    - use table favorites. Join favorites with tweets and to filter by user_id for the user whose favorites we want to get. Columns for joins are tweet_id in favorites and id in tweets.
    - add two indexes: user_id and tweet_id

Do you think you could support with our database design the ability to display a page for a given user with their latest tweets that were favorited at least once?

- Use the Table favorites but instead of filtering on user_id, we will have to the user_id from tweets table. Join 2 tables: favorites, tweets.  Filter by user_id in tweets. Already have indexes for tweet_id in favorites table, and the other in id field in table tweets. Also have index on user_id in tweets table.
- TODO queries:

1. Page that shows for a user a list of recent tweets that this user authored or favorited, ordered by date of creation
2. For a given user A, build a page showing the recent tweets authored by users that A is following. 

After creating indexes, writes are slower, but the benefits for read operations are significant.

Useful skill to design relation database schemas, to optimize them and to have a discussion. 


![](https://github.com/jimmylongphan/javaInterview/blob/master/images/twitter_problem_system_design.png)


### Buildingi a RESTful API

How the front-end talks to the back-end system. Expose a RESTful API on the back-end, has endpoints returning JSON objects as responses.
- Fetch the profile details for a given user. It will return a JSON object containing the data fields of a given user if found or return status code 404 if not found.
    
    `GET /api/users/<username>`

- Get the tweets of a user ordered by date. Can also have query parameters telling back-end we want paginated tweets. Default behavior returns recent 20. 

    `GET /api/users/<username>/tweets`

- Get the tweets to load next 20, or paginated results. Backend will get the 4th page of 20 tweets, instead of the 1st page with 20 tweets. 

    `GET /api/users/<username>/tweets?page=4`

- Get users following a target user, and the followed of that target user

    `GET /api/users/<username>/followers`
    `GET /api/users/<username>/followees`

- Creating a new tweet

    `POST /api/users/<username>/tweets`

- Following a user
    
    `POST /api/users/<username>/followers`

- Get list of all users that favorited a tweet

    `GET /api/users/<username>/tweets/<tweet_id>/favorites`

- Favoriting a tweet

    `POST /api/users/<username>/tweets/<tweet_id>/favorites`

There will be several endpoints to make the application work. They are based on our main entities. 
Need authentication to allow only valid users to our API.

Follow-up

- Identify bottlenecks and scale the system
- Add complications to the problem and lead the discussion

## Additional Considerations

### Increased number of read requests

First place of bottleneck is the database. It could be overwhelmed by all the read requests.

1. Replication: increase the number of database instances that hold a copy of the data and allow the application to read this data. But will increase write requests
2. Shard: spread the data across different machines. Helps if we need to write more data than before. 

Web application could not handle the load and lead to slow response times. Our high-level design allows horizontal scaling to run the application. Instruct the load-balancer to send requests to the additional machines. 

Third party services like Amazon or Heroku are beneficial because they can add new machines to your environment. Just need to pay for them. Amazon has a large stack of services that provide reliable and scalable environment.

Improve load balancing. It could be a bottleneck if there is only one. Use DNS and direct requests for our domain to different machines while also acting as load balancers.

### Scaling the database

If the read/write requests per second are increased significantly. For relational database, the proper indexes running on a single machine could be overloaded. 
- Use memory cache solution in front of the database such as Redis or Memcached to store the results from the read requests. 

Data can grow quickly. Partition the data and store it in separate servers to increase availability and spread the load. Sharding the data could be good approach. But it also adds complications.

### Unexpected traffic

Some users will have more followers than others. Some tweets will have many retweets for a period of time. This will increase the load on our database. Cache solution will help a lot. Retrieve the popular and repeating requests from the application and avoid querying the database.

There can be peak usage on the servers. If the servers do not respond quickly enough, they can timeout. Auto-scaling of computing nodes will help such as the ones from Amazon and Heroku. 