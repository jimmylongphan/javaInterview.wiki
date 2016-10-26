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
 - 



[Twitter part 2] (http://blog.gainlo.co/index.php/2016/02/24/system-design-interview-question-how-to-design-twitter-part-2/)

[Twitter HiredInTech] (https://www.hiredintech.com/classrooms/system-design/lesson/67)