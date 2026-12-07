# Bot.TwitterIntegrationLayer

Connects Twitter direct messages to a bot built on the Microsoft Bot Framework, using the Direct Line API.

Direct messages sent to a Twitter account are received through Twitter's webhooks, passed to the bot over Direct Line, and the bot's replies are sent back as direct messages.

## Projects

| Project | Purpose |
|---|---|
| `Lib.Twitter.Webhooks` | Twitter webhook handling, request authentication, webhook subscription management and sending direct messages |
| `Lib.Twitter.Adapter` | Adapter that connects the webhook layer to the Direct Line client |
| `Lib.DirectlineAPI` | Wrapper around the Bot Framework Direct Line client |
| `TwitterDirectLineInterface` | ASP.NET Core web app that hosts the endpoints |

## Status

Older code that targets .NET Core 3.1, which is out of support. You need your own Twitter developer credentials and a Bot Framework bot with a Direct Line secret. Nothing in this repository contains credentials.
