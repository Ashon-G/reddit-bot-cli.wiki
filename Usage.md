**Running the Bot:**

Once you’ve configured your bot, you can run it with the following command:

```bash
reddit-bot-cli --config /path/to/config.ini
```

For example:

```bash
reddit-bot-cli --config reddit_bot/config.ini
```

The bot will monitor the specified subreddits and post a comment when it detects any of the configured keywords.

**Command-line Arguments:**

- `--config` : Specify the path to your configuration file (default: `config.ini`).
- `--create-config` : Create a new configuration file interactively.

---

### **Logging and Monitoring**

---

**Bot Logging:**

All bot activity is logged in the `logs/bot.log` file. You can check this log to see the posts the bot found, when it posted a comment, and any errors or warnings.

**Sample Log Entry:**
```
2024-10-10 14:32:03 INFO Found post in subreddit 'example_subreddit' with matching keyword 'example_keyword'
2024-10-10 14:32:05 INFO Posted comment: 'This is an automated comment matching one of the keywords!'
```

