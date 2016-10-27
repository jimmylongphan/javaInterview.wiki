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
1. Get hottest articles from news websites for the past 1-2 hours. For each article, find tweets related to it and figure out which category it belongs to. 
2. Get all trending topics, get their category, show them in Moments.
  A. Categorize each tweet/topic to a category (news, sports)
  B. Generate and rank trending topics at current moment
  C. Generate and rank tweets for each topic.

[Twitter HiredInTech] (https://www.hiredintech.com/classrooms/system-design/lesson/67)