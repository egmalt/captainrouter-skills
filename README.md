# CaptainRouter agent skills

Skills that teach coding agents (Claude Code, Codex, Cursor and others) to use [CaptainRouter](https://captainrouter.com), an OpenAI-compatible API at `https://captainrouter.net/v1`.

## Install

```bash
npx skills add egmalt/captainrouter-skills
```

## Skills

| Skill | What it does |
|---|---|
| [captainrouter](skills/captainrouter/SKILL.md) | Base URL, API key, models, Python/JS/curl examples for chat, streaming and images, errors, `thread-id` and `X-Client-Request-ID` headers. |

Get an API key in the dashboard: https://captainrouter.com/app/ and export it as `CAPTAINROUTER_API_KEY`.

## License

MIT
