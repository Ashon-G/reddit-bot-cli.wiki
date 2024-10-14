**1. Why is my bot not posting comments?**
   - Make sure your configuration file is correct and contains valid Reddit API credentials.
   - Check if the keywords you’re monitoring are actually appearing in posts.
   - Ensure the bot has the correct permissions to post comments on Reddit.

**2. How do I monitor multiple subreddits?**
   - In your `config.ini`, list the subreddits you want to monitor, separated by commas:
   ```ini
   subreddits = subreddit1, subreddit2, subreddit3
   ```

**3. Can I customize the comment the bot posts?**
   - Yes! In your configuration file, set the `comment_text` to whatever you’d like the bot to post:
   ```ini
   comment_text = This is my custom automated comment!
   ```

