# Route: `/` User

## Redux
- Session: current user
- buddies: all user's buddies joined with most recent round
- rounds: all rounds of user's friends
- sites: 
- comments:

## Local State:

- most recent round bought by a friend
- number of rounds bought for user with status unfulfilled

### Card Component
- likes
- Site info
- comment on round

# Route: `/` Owner

## Redux
- Session: current user
- buddies: 
- rounds: all rounds from site by date created
- sites: Owner's selected site

## Local State:

- most recent round bought by a friend
- number of rounds bought for user with status unfulfilled
- most recent round bought for site
- rounds bought for user
- Total balance of account

### Analytics Dashboard
- various payment info
- various rounds info

# Route: `/sites`

## Redux
- Session: current user
- buddies: all current user's buddies join most recent round
- rounds: 
- sites: All sites matching query
- comments:

## Local State: 

### Site Card
- Most highly rated drink at site
- total number checkins at site
- buddies with checkins at this site
- Whether site is saved

# Route: `/sites/:id`

## Redux
- session: current user
- buddies: all current user's buddies join most recent round
- rounds: all rounds for current site by most recent
- sites: current site
- comments: all comments for current site
- drinks: all drinks on menu at current site

## Local State:

- last date user was there

### Round Card:
- round info
- user for round
- comment for round
- whether liked by current user
- replies to comment

# Route: `/user/:id`

## Redux
- session: current user
- buddies: all current user's buddies join most recent round
- rounds: all current user's rounds
- sites: all current user's rounds sites
- comments: 
- drinks: all current user's rounds drinks

## Local State:
- num rounds bought recently (week/month)

### Site Card:
- site rating
- user's rounds per each site
- comments per round
- user checkins per site
- user's review for a drink
