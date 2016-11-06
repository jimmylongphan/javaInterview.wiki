[Design News Feed 1](http://blog.gainlo.co/index.php/2016/03/29/design-news-feed-system-part-1-system-design-interview-questions/)

[Design News Feed 2](http://blog.gainlo.co/index.php/2016/04/05/design-news-feed-system-part-2/)

[Yahoo’s New Research Model](https://yahooresearch.tumblr.com/post/139436148571/yahoos-new-research-model)

[Etsy Activity Feeds Architecture](http://www.slideshare.net/danmckinley/etsy-activity-feeds-architecture/)

[Twitter’s Approach](http://www.slideshare.net/nkallen/q-con-3770885)

## Question

Design a news feed system for Facebook. When users go to their home page, they will see updates from their friends based on a an order. Feeds can contain images, videos, text, and the user can have multiple friends.

## Subproblems

Divide into front-end and back-end. Covering three back-end subproblems.

1. Data model: Schema to store user and feed object. Trade-offs when we try to optimize the system on read/write.
2. Feed ranking: ranking based chronologically.
3. Feed publishing: Publishing is trivial for hundreds of users. But for millions of users, there is a scale issue.

## Data model

1. User object: store userID, name, registration date, etc.
2. Feed object: feedID, feedType, content, metadata, images, videos

Relational database

1. user-feed relation: Create a user-feed table that stores userID and corresponding feedID. For a single user, it can contain multiple entries if he has published many feeds.
2. friend relation: Create a friend table. Adjacency list is most common. It is a collection of unordered lists that represent a finite graph.  If we see all the users as nodes in a giant graph, edges that connect nodes are a friend relation. Use a friend table that contains two userIDs in each entry to model the edge. Easy to fetch all friends of a user or check if two users are friends.

## Data model - part 2

Let's say we fetch all friends of a user. The system will get all userIDs of friends from friend table. Then goes through each userID and gets their feedIDs from the user-feed table. Then feed content is fetched from the feedID in the feed table. This results in 3 joins, which affects performance.

Can optimize through denormalization, which adds redundant data and reduce the joins to speed up read. Store the feed content together with the feedID in the user-feed table so we don't need the feed table anymore.

Disadvantages:

- Data redundancy: We are storing redundant data, which occupies storage space, but speeds up reads
- Data consistency: Whenever we update the feed, we need to update both the feed table and the user-feed table. Increases complexity of the system. 
- Decide to optimize either read or write.

## Ranking

Most straightforward way to rank feeds by their creation time. But Facebook also ranks important feeds on top.
Why do we want to change the ranking? How do we evaluate the ranking is better?

Reasons to improve ranking: user stickiness, retention, ads revenue.
A better ranking system can significantly improve these metrics.

How do we rank feeds?
Can calculate a feed score based on various features and rank feeds by their score. This is the most common approach to ranking.

We can select several features that are relevant to the feed: share, like, comments, time of update, images, videos. Then we compute the rank by these features through a linear combination.

## Ranking - continued

First select features/signals that are relevant and then figure out how to combine them to generate a score.

Features and calculation algorithm.
Facebook uses EdgeRank
For each news update you have, whenever another user interacts with that feed, they're creating an edge (actions, likes, comments).

Edge rank uses 3 signals:

1. Affinity score: For each news feed, affinity score evaluates how close you are to this user. Means you are more likely to care about feeds from your friends than strangers.
2. Edge weight: Importance of an edge such as comments are worth more than likes.
3. Time decay: Older stories are less interesting and so have less score. 
To calculate, for each feed you create, multiply these factors for each edge and then add the edge scores together to have the EdgeRank. Higher ranks are more likely to appear

## Affinity score

Interactions such as comment, like, tag, and share are strong signals for how close people are. Different interactions have different weights such as comments are heavier than likes.

In time factor, if you used to interact with a friend a lot but decreased recently, their affinity will decrease and also each interaction will have a time decay factor.

## Feed publishing

If a user loads all the feeds from friends, it can be costly if that user has lot of friends and each of them have numerous updates. To load all feeds from friends, the system requires at least 2 joins (get friends list and feed list)

Approaches to feed publishing:

1. Push: once a user has published a feed, we push the new feed to all their friends. The advantage is that you do not need to go through your friends list and get their feeds. It reduces read operation. The downside is that the write operation is large because there can be a lot of friends for the feed.
2. Pull: Feeds only fetched when users are loading their home pages. This approach is good for write because it happens less often. But read operation can be slow because there may be a lot of friends and content. Even using denormalization which duplicates data may not be enough.

## Selective fanout

Process of pushing an activity to all of your friends. Push is fanout on write. Pull is fanout on load.

Further optimizations:
If we are mostly using push model, then we can disable fanout for high profile users and other people can only load their updates during read. This is because the push can be costly for high profile user because they have a lot of friends. This can save resources.

Once a user publishes a feed, we can limit the fanout only to their active friends. For non-active users, push is a waste because they never come back to consume their feeds.

## Summary

80/20 rule: 80% of cost comes from 20% of features/users. Optimizations are about identifying the bottleneck. The feed system is popular because it is widely used by many products.

