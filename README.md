# upstream-release-notifier
Checks upstream repositories for releases and posts to one or more slack channels

## Configuration
1. Add a repository secret named `SLACK_BOT_TOKEN` with a bot token from your custom Slack app. Make sure the bot token has `chat:write` scope (or `chat:write.public`). If you don't provide `chat:write.public`, the bot will need to be invited to _any_ channel it posts to - with `chat:write.public` it only needs to be invited to private channels.
2. Invite the bot to the target channel in slack with `/invite @botname` (required for private channels, potentially required for public channels depending on bot token scope).
3. Create/update `repos.json` in the root of this repo to map an upstream repository to one or more slack channels:
```json
{
  "owner1/repo1": ["channelname1"],
  "owner2/repo1": ["channelname1", "channelname2"]
}
```

Private channels must use channel ID instead of name.

4. Optionally update the Github action workflow (`.github/workflows/release-notifier.yml`) to modify schedule or anything else.
