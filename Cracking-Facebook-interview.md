Monday November 7, 2016 6:30 PM

Reasons

1. Be more comfortable
2. Be more prepared
3. Avoid common mistakes

Gayle.com -> Events
Email: g@gayle.com
Subject: fbprep

## What to expect

1. Phone - Coding
2. Onsite
  - 1/2 Behavioral
  - 1/2 Coding
  - Design
  - Coding
  - Coding

5 minutes - Prior Experience
Question #1
Question #2
5 minutes - Questions FOR Interviewer

## Behavioral Questions

2 minute pitch
  - shows of success
  - prompt the interviewer
  - hobbies
    - Run 100 marathon, quit at 60.  Shows work ethic and persistence.

## Past Work
2-3 Projects

- Hard/Cool
- You were central
- Technical depth

All Past Work

- Challenges, work
- Be Passionate, Be Knowledgeable, Be a good teammate

## Design Questions

- Everybody except new grad
- Particular for your backend
- Design an email system, or tinyURL

### WWYDAW

What Would You Do At Work?

### How to approach

1. Scope the Problem
  - Ask Questions
  - Make appropriate assumptions
2. Define Key Components
  - Can be somewhat naive
3. Identify Issues
4. Discuss Top -> Down

### How to Act

1. Drive
  - Lead the process
  - Be open about issues
2. Teamwork
  - Be open to feedback
  - Tweak as necessary
3. Use the whiteboard

### How To Prepare

1. Read about design of major companies
  - Think, don't memorize
2. Know Key concepts
  - Tasks, sharding, caches.
  - Web stack, REST, etc.
3. Practice back-of-the-envelope calculations

## Algorithms

### Why

1. Analytical skills
2. How you think
3. Make tradeoffs
4. Push through hard problems
5. Communication
6. Strong CS fundamentals

#### Data Structures

1. ArrayLists
2. Hash Tables
3. Tree (Tries) & Graphs
4. Linked Lists
5. Stacks / Queues
6. Heaps

#### Algorithms

#### Concepts

1.
2.
3.
4. Memoization / Dynamic Programming

### Preparation

1. Master Big O
2. Implementation DS/Algorithms
3. Practice with interview questions
4. Code on paper/whiteboard
5. Mock interviews
6. Push yourself

### Coding tips

1. Listen (for clues)
Anagram server: rates -> aster, stare, taser, tears
      - sorted
    - If it is on a server, then the server must be doing something
    - Clue: why is it on a server? Cache, access to databases, pre-computation
    - Build a map:  Key(word) : Value (list of anagram words)
2. Draw an Example
Find # elements, Intersection of Two Sorted Arrays
- Don't tree just easy positive cases
- Make example Big Enough and General Purpose
3. Brute Force / Naive
4. Optimize

### Optimize problems

1. Look for BUD: Bottlenecks
  - Bottleneck: searching, O(M*N)
  - Can we do faster? Binary search, or HashSet
    - Use 2 pointers, we know it is already sorted
  - Example: a^3 + b^3 = c^3 + d^3, Find all values 1 <= a,b,c,d <= 1000
    - O(n^4)
    - Faster way? Don't need to look for D. 
      - Compare c^3 + d^3 and already store it first
2. Space/Time Tradeoffs
  - Precomputing: Find rectangle with biggest sum
  - good example is minimum Cost: square
3. Do it yourself
  - Find permutations of s within b
4. Recursion
  - Use but don't cling to recursion instinct
  - try bottom-up
  - "backtracking"
  - "draw call-tree"
  - Subsets of a set
  - Subsets of {S1, ... Sn-1}
5. Walk Through
  - Know the variables
6. Write Beautiful code

### How to write whiteboard code

1. write straight
2. top-left corner
3. Use arrows if needed
4. error cases
5. good style
  - Abbreviate on declarations:  HM<S, I> myHashMap = new ...
6. modularize (upfront)
  - Don't have one giant method
  - Write top-down, create your skeleton
  - Fill in the details in each code portion
7. Testing
  - First Analyze: What's it doing, anything looks weird?, error hot spots
  - Then use test cases: small, edge, bigger
  - BUT: test code, no algorithm, think as you test, think before you fix

## Questions for Your Interviewer

1. What's made you happy/unhappy?
2. What are your goals?
3. Culture & work style
4. Career paths
5. Technology

## Final thoughts

1. Be a great teammate
2. Be a great engineer

Another slides on system design, 
CrackingTheCodingInterview.com

