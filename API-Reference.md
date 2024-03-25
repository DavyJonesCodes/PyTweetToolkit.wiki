This section of the documentation serves as a comprehensive guide to the classes, methods, and models available in PyTweetToolkit. Here, you can find detailed information on how to use the toolkit to interact with Twitter.

# Overview

- Brief description of the API
- Authentication requirements
- Rate limiting and best practices

# Classes

## BookmarkActions API Reference

The `BookmarkActions` class in PyTweetToolkit is dedicated to managing Twitter bookmarks. This class allows users to bookmark tweets, remove bookmarks, and retrieve a list of bookmarked tweets using Twitter's GraphQL API. It inherits from an authentication base class for necessary credentials handling.

**Rate Limits:**
- `bookmark_tweet`: 500 actions per 15-minute window
- `unbookmark_tweet`: 500 actions per 15-minute window
- `get_bookmarks`: 500 actions per 15-minute window

**Methods:**
### Bookmark Tweet
- **`bookmark_tweet(self, tweet_id: str) -> tweet_model.Tweet`**
  
  Bookmarks a specified tweet.
  
  - *Parameters:* `tweet_id` (str) - The ID of the tweet to bookmark.
  - *Returns:* `tweet_model.Tweet` - An instance representing the bookmarked tweet.
  - *Raises:* HTTP errors or specific exceptions based on API response.
  - *Rate Limit:* 500 actions per 15 minutes.

---

### Unbookmark Tweet
- **`unbookmark_tweet(self, tweet_id: str) -> tweet_model.Tweet`**
  
  Removes a bookmark from a specified tweet.
  
  - *Parameters:* `tweet_id` (str) - The ID of the tweet to unbookmark.
  - *Returns:* `tweet_model.Tweet` - An instance representing the tweet post-unbookmark.
  - *Raises:* HTTP errors or specific exceptions based on API response.
  - *Rate Limit:* 500 actions per 15 minutes.

---

### Get bookmarks
- **`get_bookmarks(self, cursor: str = "") -> tuple[list[tweet_model.Tweet], str, str]`**
  
  Fetches a list of bookmarked tweets, with pagination support.
  
  - *Parameters:* `cursor` (str, optional) - Pagination cursor for bookmark retrieval.
  - *Returns:* `tuple[list[tweet_model.Tweet], str, str]` - A tuple containing a list of bookmarked tweets, the next cursor, and the previous cursor.
  - *Raises:* HTTP errors or specific exceptions based on API response.
  - *Rate Limit:* 500 actions per 15 minutes.