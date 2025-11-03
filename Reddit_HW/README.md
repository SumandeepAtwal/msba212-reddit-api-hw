### Assignment Overview

This project uses the Reddit API with the PRAW library to collect posts from three subreddits: r/nosleep, r/LetsNotMeet, and r/creepypasta.  
The data is then cleaned, combined, and exported to a single CSV file (`reddit_data.csv`) for analysis.

### How to Run

1. Prerequisites:

- Python 3.8+
- A Reddit Developer account (to get `client_id`, `client_secret`, and `user_agent`)


2. Installation: Install the following libraries

- praw
- pandas
- python-dotenv

3. Configuration: Explain how to set up the .env file with API credentials.

Create a .env file in the same folder and include your Reddit API credentials.
- REDDIT_CLIENT_ID=your_client_id
- REDDIT_CLIENT_SECRET=your_client_secret
- REDDIT_USER_AGENT=your_user_agent


4. Execution: The exact command to run your script (e.g., python reddit_code.py)

Use jupyter notebook and run each cell in MSBA212_Reddit_Code.ipynb

### Output description

The final reddit_data.csv file contains the following columns:

title: The full title of the post.

score: The net score (upvotes minus downvotes).

upvote_ratio: Ratio of upvotes to total votes; a proxy for quality.

num_comments: The total number of comments on the post.

author: The username of the post’s author.

subreddit: The subreddit where the post originated.

url: The external URL the post links to (if not a text post).

permalink: The permanent URL to the Reddit post itself.

created_utc: The Unix timestamp of post creation.

is_self: True if it is a text-only post, False otherwise.

selftext: The body text of the post (truncated to 500 characters).

flair: The category flair or tag assigned to the post.

domain: The domain of the linked content (e.g., “github.com”).

search_query: The search term used to find this post (if applicable).

