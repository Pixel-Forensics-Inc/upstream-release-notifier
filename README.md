# upstream-release-notifier
Checks upstream repositories for releases and posts to one or more slack channels

## Configuration
1. Add a repository secret named `SLACK_WEBHOOKS` to map slack channel names to slack webhooks, like:
```json
{
  "channelname1": "https://hooks.slack.com/services/1.....",
  "channelname2": "https://hooks.slack.com/services/2....."
}
```

2. Create/update `repos.json` in the root of this repo to map an upstream repository to one or more slack channels:
```json
{
  "owner1/repo1": ["channelname1"],
  "owner2/repo1": ["channelname1", "channelname2"]
}
```

3. Optionally update the Github action workflow (`.github/workflows/release-notifier.yml`) to modify schedule or anything else
