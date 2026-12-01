# Post Social for Claude

Schedule, publish and track social media posts from Claude. This plugin connects Claude to
[Post Social](https://www.postsocial.xyz) and teaches it how to post the way you ask: on
Instagram, Facebook Pages, Threads, YouTube Shorts, TikTok, LinkedIn, Bluesky and X.

## What you can ask for

- "Schedule a Bluesky post for tomorrow at 9am."
- "What do I have scheduled this week?"
- "How did my posts do over the last 30 days?"
- "Move Friday's post to Monday morning."

Claude writes the post with you, checks it against each platform's rules, and schedules or
publishes it only when you say so. It can also save drafts, edit or cancel posts that
haven't gone out, show the live link for each post, and summarize your stats.

## What you need

A Post Social account with at least one social account connected. You connect accounts
yourself at [postsocial.xyz](https://www.postsocial.xyz); Claude can't connect one for
you. The first two social accounts are free.

## Install

In Claude Code:

```
/plugin marketplace add sirakinb/post-social-claude-plugin
/plugin install post-social@post-social
```

The first time Claude uses Post Social, a sign-in page opens. Sign in to Post Social and
press Allow. You can disconnect Claude at any time in Post Social.

## What is in this plugin

- A connection to the Post Social server at `https://www.postsocial.xyz/mcp`, with sign-in
  through OAuth.
- One skill, `post-social`, with plain instructions for Claude on posting safely.

There are no hooks, scripts or programs in this plugin, and nothing is installed on your
computer.

## What it sends and where

The plugin talks only to Post Social. When you ask Claude to post, it sends the caption,
the times, the accounts you chose, and links to any media to the Post Social server. Media
files are stored in Post Social's own storage. Post Social then publishes to the social
accounts you connected. Nothing is sent anywhere else, and the plugin does not read your
other conversations or files.

## Privacy

What Post Social stores and for how long is in the
[privacy policy](https://www.postsocial.xyz/privacy). To delete your data, see
[data deletion](https://www.postsocial.xyz/data-deletion).

## Help

- Documentation: [postsocial.xyz/docs](https://www.postsocial.xyz/docs)
- Troubleshooting: [postsocial.xyz/docs/troubleshooting](https://www.postsocial.xyz/docs/troubleshooting)
- Email: support@postsocial.xyz

## License

MIT. See [LICENSE](LICENSE). The license covers the files in this repository, not the Post
Social service. Use of the service is under the
[terms of service](https://www.postsocial.xyz/terms).
