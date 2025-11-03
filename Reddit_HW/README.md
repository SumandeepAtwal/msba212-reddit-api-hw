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
