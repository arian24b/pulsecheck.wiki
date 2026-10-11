# Notifications

**Language:** English · [فارسی](FA-Notifications)

pulsecheck calls `shoutrrr send --url <url> --message <text>` for every URL. How shoutrrr is started is set by `shoutrrr_bin`:

| Value | Behaviour |
|---|---|
| `auto` (default) | `docker run --rm nickfedor/shoutrrr:<version> send …` if Docker works (`docker info` succeeds), otherwise the `shoutrrr` binary on `PATH` |
| `docker` | Always the docker image |
| a path, e.g. `/usr/local/bin/shoutrrr` | Always that binary |

`shoutrrr_image` (default `nickfedor/shoutrrr:0.21.2`) chooses the image; the first send pulls it. Without Docker, install the binary from the [releases page](https://github.com/nicholas-fedor/shoutrrr/releases) (`pulsecheck init` does this for you):

```bash
curl -fsSL https://github.com/nicholas-fedor/shoutrrr/releases/download/v0.21.2/shoutrrr_linux_amd64_0.21.2.tar.gz | sudo tar xz -C /usr/local/bin shoutrrr
shoutrrr --version
```
Other platforms: pick the matching file (`linux_arm64v8`, `macOS_arm64v8`, …) from the same release.

## URL examples (verified with shoutrrr 0.21.2)
| Service | URL |
|---|---|
| Telegram | `telegram://BOT_TOKEN@telegram?chats=@channel` (or a numeric chat id) |
| Discord | `discord://TOKEN@WEBHOOK_ID` |
| ntfy | `ntfy://ntfy.sh/your-topic` |
| Email | `smtp://user:pass@mail.example.com:587/?from=a@example.com&to=b@example.com` |
| Slack (bot) | `slack://xoxb:BOT_TOKEN@CHANNEL_ID` |
| Generic webhook | `generic://example.com/hook` |

Many more services exist. Useful commands:
```bash
shoutrrr docs            # list services
shoutrrr docs telegram   # options for one service
shoutrrr verify --url "<url>"   # check a URL without sending
shoutrrr generate telegram      # build a URL interactively
```
### Serverless (Vercel and Cloudflare Workers)
These cannot run the shoutrrr program, so pulsecheck sends the alert itself with an HTTPS request. It understands the shoutrrr URL format for these services (all example URLs below were checked with `shoutrrr verify`):

| Service | URL |
|---|---|
| Telegram | `telegram://BOT_TOKEN@telegram?chats=@channel` |
| Discord | `discord://TOKEN@WEBHOOK_ID` |
| Slack webhook | `slack://hook:T0000000-B0000000-XXXXXXXXXXXXXXXX@webhook` |
| Slack bot | `slack://xoxb:123456789012-1234567890123-TOKEN@CHANNEL_ID` |
| ntfy | `ntfy://ntfy.sh/topic` (`ntfy://user:pass@host/topic`, `?scheme=http`) |
| Gotify | `gotify://host/path/TOKEN` (`?disabletls=yes`) |
| Pushover | `pushover://:API_TOKEN@USER_KEY?devices=phone` |
| Mattermost | `mattermost://bot@host/HOOK_TOKEN/channel` |
| Rocket.Chat | `rocketchat://bot@host/TOKEN_A/TOKEN_B/channel` |
| Google Chat | `googlechat://chat.googleapis.com/v1/spaces/ID/messages?key=K&token=T` |
| Zulip | `zulip://bot%40host:KEY@host/?stream=alerts&topic=pulsecheck` |
| Bark | `bark://:DEVICE_KEY@host/` |
| Any webhook | `generic://host/path` (JSON `{"message": "..."}`; `?disabletls=yes`, `?messagekey=text`) |

Anything else (email, Matrix, Teams, ...) prints `notify failed: ... not supported here` and nothing is sent. For those use the CLI/CI/cron mode, or point `generic://` at your own webhook that forwards the message. See [Serverless](Serverless).

URLs contain secrets: put tokens in environment variables (`${TG_TOKEN}`) or CI secrets, never in the file.

## Routing
```yaml
notify:                      # everything goes here by default
  urls: ["ntfy://ntfy.sh/team-alerts"]
  events: [down, up]
sites:
  - name: payments
    url: https://pay.example.com
    notify:                  # this site only goes to the on-call channel, including degraded
      urls: ["telegram://${TG_TOKEN}@telegram?chats=${ONCALL}"]
      events: [down, up, degraded]
```
Test any change with `uv run pulsecheck test-notify` (it uses the global `notify`).

## Messages
The texts are the built-in defaults and can be changed with `messages:` in the YAML (keys `down`, `reminder`, `degraded`, `up`, `ssl_warn`, `test`). See the [YAML reference](YAML-Reference).
