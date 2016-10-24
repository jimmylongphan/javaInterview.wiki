[Design Hit Counter](http://blog.gainlo.co/index.php/2016/09/12/dropbox-interview-design-hit-counter/)

## Simple case

Store all visitors with the timestamps in the database. When we want the value, we go to the database and filter and count. Sort the values by timestamp. Time complexity is O(N) where N is the number of visitors.

## Let's optimize

If we only need numbers for the past minute instead of any time range, we can remove features and optimize our solution. 
Only keep users for the past minute and only update a list and its length. This reduces the cost of fetching numbers, but we still have to update our list.

Use a queue or a linked list to store only users from the past minute. Keep all the elements in order and when the earliest user has data past a minute, we can remove it from the list and update the length.
Time complexity becomes O(1).

## Space optimization

To save even more space, keep only the user timestamp in the list instead of the user object.
To improve upon saving space, can we compromise on accuracy?
Instead of tracking users from the past minute, an we track only users from the past second?
To get visitor numbers for the past minute, we keep a linked list of 60 spots representing the past 50 seconds. Each spot stores the visitor number of that second. So every second, we remove the earliest spot from the list and add a new one with the visitor number of the past second. To get the visitor of the past minute, we sum the 60 spots.

Control the trade off between accuracy and space by adjusting the unit. We can have 30 spots, but every spot represents 2 seconds instead of 1.

## Concurrent requests

If there can be multiple users visiting the site, how do we still count?
When 2 requests update the list simultaneously, there can be race conditions. Most common solution is to lock the list when updating and unlock when finished. But the lock may the bottleneck if there are many concurrent requests.

## Distribute the counter

Distributed systems significantly reduce the burden of a single machine by scaling the system to multiple nodes, but adds complexity.

If particular machines get more traffic than others, then that machine is not fully utilized. In designing this system, we can hash the users email and distribute by the hash. To count the number, each machine works independently to count its own users for the past minute. To get the global number, we add up all of the counters.

## Summary

Solution is not the most important thing in the post. Focused on is to illustrate how to analyze the problem. Trade-ff is a great concept to be familiar with. 
