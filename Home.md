A reader webapp (and potentially commenting too) for the daily thread that breaks up the total list of comments into multiple vertical columns. Think 5 twitch chats next to eachother, leftmost is the oldest users, it's slower, the chat is allegedly more informative, and as you go right the sort changes, where the rightmost is basically twitch chat with new users. The user can change the sort from things like age left to right, karma left to right, and filter with new/top/etc.


STACK:
- Netlify
- React
- Material UI
- (insert reddit client library here)


SPEC:
- Users / Auth
  - (Discovery) what is needed to hit the apis we need? Do we need auth

- Posts
  - Sorted by account age, karma in wsb
  - Tabs grouping (what exactly? age / karma?)
  - 


# REDDITAPI

## DOCS

https://www.reddit.com/dev/api

## FETCH COMMENTS

Do we do this on a poll?  How do we ensure we no comments are missed or skipped?

I am not seeing this on the docs, this was taken from the `Subreddit-Streamer` project

EXAMPLE: https://www.reddit.com/r/wallstreetbets/comments/.json?sort=new&limit=10

## FETCH USER

Since we want to sort comments by user things such as karma, and age of account, we need to first fetch all comments, then aggregate all those usernames in each comment, and fetch the details on the user.

https://www.reddit.com/dev/api/#GET_user_{username}_about

EXAMPLE: https://www.reddit.com/user/OPINION_IS_UNPOPULAR/about/.json
