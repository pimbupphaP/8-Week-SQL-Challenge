# [Case Study #7: Data Mart](https://8weeksqlchallenge.com/case-study-6/) 

## Introduction
Clique Bait is not like your regular online seafood store - the founder and CEO Danny, was also a part of a digital data analytics team and wanted to expand his knowledge into the seafood industry!

## Problem Statement
In this case study - you are required to support Danny’s vision and analyse his dataset and come up with creative solutions to calculate funnel fallout rates for the Clique Bait online store.

- `users` : Customers who visit the Clique Bait website are tagged via their `cookie_id`.
- `events` : Customer visits are logged in this events table at a `cookie_id` level and the `event_type` and `page_id` values can be used to join onto relevant satellite tables to obtain further information about each event. The `sequence_number` is used to order the events within each visit.
- `event_identifier` : Shows the types of events which are captured by Clique Bait’s digital data systems.
- `campaign_identifier` : Shows information for the 3 campaigns that Clique Bait has ran on their website so far in 2020.
- `page_hierarchy` : Lists all of the pages on the Clique Bait website which are tagged and have data passing through from user interaction events.


## Case Study Questions
- [Part A. Digital Analysis](https://github.com/pimbupphaP/8-Week-SQL-Challenge/blob/91d1df92dd11022bd60c60143c225d3533029480/%236%20Clique%20Bait/%23A.%20Digital%20Analysis.md)
- [Part B. Product Funnel Analysis](https://github.com/pimbupphaP/8-Week-SQL-Challenge/blob/91d1df92dd11022bd60c60143c225d3533029480/%236%20Clique%20Bait/%23B.%20Product%20Funnel%20Analysis.md)
- [Part C. Campaign Analysis](https://github.com/pimbupphaP/8-Week-SQL-Challenge/blob/91d1df92dd11022bd60c60143c225d3533029480/%236%20Clique%20Bait/%23C.%20Campaign%20Analysis.md)
