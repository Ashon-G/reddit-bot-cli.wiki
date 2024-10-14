**Setting Up Your Configuration File:**

Before using Reddit Bot CLI, you need to set up a configuration file containing your Reddit API credentials and bot settings.

1. Run the following command to create the configuration interactively:

   ```bash
   reddit-bot-cli --create-config
   ```

   This will prompt you to enter the following details:
   - Reddit Client ID
   - Reddit Client Secret
   - Reddit Username
   - Reddit Password
   - Reddit User Agent
   - Subreddits to monitor (comma-separated)
   - Keywords to search for (comma-separated)
   - Comment text to post when a match is found

2. Alternatively, manually create a `config.ini` file like this:

   ```ini
   [reddit]
   client_id = YOUR_CLIENT_ID
   client_secret = YOUR_CLIENT_SECRET
   username = YOUR_USERNAME
   password = YOUR_PASSWORD
   user_agent = YOUR_USER_AGENT

   [bot_settings]
   subreddits = subreddit1, subreddit2
   keywords = keyword1, keyword2
   comment_text = This is an automated comment!
   ```

**How to Get Reddit API Credentials:**

To get your Reddit Client ID and Client Secret, follow these steps:
1. Go to the [Reddit Developer Apps page](https://www.reddit.com/prefs/apps).
2. Click **Create App** or **Create Another App**.
3. Fill out the form:
   - Choose `script`.
   - Name your app.
   - Set the redirect URI to `http://localhost:8080`.
4. Once created, copy your **Client ID**, **Client Secret**, and set a **User Agent** (e.g., `reddit-bot-cli/1.0`).

