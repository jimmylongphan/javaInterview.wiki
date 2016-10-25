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
- 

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

[Understanding the mission of our company and how far we've come] (https://medium.com/@bchesky/a-great-new-year-650331381a41#.97qsbf1lg)

- find a place to write
- tour, but stay in homes
- live in castle, or boat, treehouse, smarthouse
- a home is anywhere you belong, not just a house
- keys to the world with surprises
- Economy powered by people and sharing
- Started with 3 airbeds: now in 190 countries, except 4: Cuba, Syria, North Korea, Iran
- local economies, diplomacy on street level

