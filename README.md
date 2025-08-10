🐦 Twitter X – Post Scrappion
An n8n-powered workflow that scrapes posts from Twitter (X) based on user queries, cleans and formats the data, and saves it directly to Airtable.
Perfect for tracking trends, hashtags, or specific keywords in real time.

✨ Features
Interactive Trigger – Starts when a chat message is received in n8n.

Advanced Search – Uses the Twitter API to fetch top posts for a given query.

Data Cleaning – Removes duplicates and formats dates into a human-readable format.

Comprehensive Metrics – Captures likes, retweets, replies, quotes, views, and bookmarks.

Airtable Integration – Stores the processed data for easy access and analysis.

🛠️ Workflow Structure
When Chat Message Received – Trigger node to start workflow.

HTTP Request – Queries Twitter/X API for posts matching the search input.

Code Node –

Combines all fetched tweets

Removes duplicates by tweet ID

Formats dates into Month Day, Year HH:MM

Airtable Create Record – Saves cleaned tweets to your Airtable base.

📋 Example Output
json
Copy
Edit
{
  "tweetId": "1234567890",
  "url": "https://twitter.com/user/status/1234567890",
  "content": "Sample tweet content here...",
  "likeCount": 120,
  "retweetCount": 45,
  "replyCount": 15,
  "quoteCount": 3,
  "viewCount": 500,
  "bookmarkCount": 2,
  "createdAt": "August 10, 2025, 10:00 AM"
}
📦 Setup Instructions
Import the JSON into your n8n instance.

Set your Twitter API key in the HTTP Request node.

Connect your Airtable API token in the Airtable node.

Activate the workflow and trigger it by sending a chat message.

⚠️ Disclaimer
This workflow is intended for educational and research purposes.
Always follow Twitter/X Terms of Service and local data protection laws.
