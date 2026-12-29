# Speech is Cheap

Chat with prerecorded audio and video up to 24 hours long across 100 languages—pull quotes and decisions, follow who said what with speaker diarization, generate SRT or VTT subtitles, and pinpoint passages with word-level timestamps. This plugin connects Hermes Agent to the remote Speech is Cheap MCP server (`https://mcp.speechischeap.com/mcp`) for prerecorded media (no live microphone or real-time streaming).

## Tools & Prompts

Tested formats: MP3, M4A, Opus, FLAC, WAV, MP4, WebM, and Ogg. Optional features include automatic per-segment language detection, speaker diarization, word-level timestamps (in JSON), audio labels (speech, music, silence, other sounds), private jobs (`private`), and text, SRT, VTT, or JSON output.

### Tools

| Tool | Access | What it does |
| --- | --- | --- |
| `transcribe` | Write | Transcribe a public `http(s)` media URL. Waits up to 25 seconds and returns the transcript or a job ID. Billed only on completion. |
| `get_transcript` | Read-only | Poll job status and retrieve paginated transcripts by job ID. |
| `cancel_job` | Write | Best-effort cancel a pending transcription job. |
| `prepare_upload` | Read-only | Return a shell command using `$SIC_API_KEY` to upload a local file (up to 2 GiB) to `upload.speechischeap.com`. Does not execute anything itself. |
| `check_access` | Read-only | Verify your API key and return current limits, supported file types, and prices. |

### Prompts

| Prompt | What it does |
| --- | --- |
| `transcribe` | Transcribe a recording and work with the resulting transcript. |
| `subtitles` | Generate SRT or VTT subtitles for a recording. |

## Install

Install and enable the plugin in Hermes Agent:

```bash
hermes plugins install speech-is-cheap --enable
```

Configure your Speech is Cheap API key (create one in the [Dashboard](https://dash.speechischeap.com/keys)):

```bash
hermes plugins config speech-is-cheap
```

Hermes stores `SIC_API_KEY` through its secret config prompt (or `$HERMES_HOME/.env`), never inside this package.

**Using another MCP client?** You can also connect `https://mcp.speechischeap.com/mcp` directly in [Cursor](https://docs.speechischeap.com/mcp/cursor/) (via OAuth) or any Streamable HTTP MCP client with `Authorization: Bearer <SIC_API_KEY>`.

## Approvals

This plugin declares `trust: untrusted` in `plugin.json` (`com.nousresearch.hermes`). Read-only tools (`check_access`, `get_transcript`, `prepare_upload`) and write-capable tools (`transcribe`, `cancel_job`) both ask for user approval before Hermes calls them, and calls fail closed in unattended or cron runs. Hermes lets you approve a tool **once**, **for the session**, or **always**—choosing **always** stops future approval prompts for that tool, including billable `transcribe` calls.

## What this plugin does on your machine and network

- **Network:** The plugin itself connects over Streamable HTTP to `https://mcp.speechischeap.com/mcp` only, which serves its tool and prompt definitions at runtime. If you run the optional shell command returned by `prepare_upload`, that `curl` command uploads the local file to `https://upload.speechischeap.com`.
- **Credentials:** The plugin sends `SIC_API_KEY` as `Authorization: Bearer ${SIC_API_KEY}` to `https://mcp.speechischeap.com/mcp`, and Hermes drops auth headers on cross-origin redirects. Running the optional `prepare_upload` command also sends `$SIC_API_KEY` to `https://upload.speechischeap.com`. The key stays in Hermes's secret config rather than this package.
- **Billing:** Completed transcription jobs are billed to your Speech is Cheap account, rounded up per started minute, with no extra MCP surcharge. Pay-as-you-go is $0.002/min (speakers +$0.002/min, word timestamps +$0.001/min, audio labels +$0.0002/min). Subscription is $20/mo including 21,600 minutes, then $0.000926/min with add-ons at half price.
- **Local files (`prepare_upload`):** `prepare_upload` only returns a `curl` command to upload a local file (up to 2 GiB) to `https://upload.speechischeap.com` using `$SIC_API_KEY`; the tool does not read local files or execute commands itself. Because this plugin declares `SIC_API_KEY` as a `config_schema` secret, Hermes strips `SIC_API_KEY` from terminal subprocesses by default, causing local upload commands to send an empty key. URL transcription via `transcribe` works without extra setup. To run local uploads inside Hermes's terminal, allow the variable in `~/.hermes/config.yaml`:

  ```yaml
  terminal:
    env_passthrough:
      - SIC_API_KEY
  ```

  Enabling `env_passthrough` exposes `SIC_API_KEY` to commands the agent runs in the terminal, so only enable it if you need local file uploads from Hermes.
- **Nothing local:** This package contains no local Python, shell scripts, background processes, or telemetry.

## Links & License

- [Hermes MCP Documentation](https://docs.speechischeap.com/mcp/hermes/)
- [Pricing](https://speechischeap.com/pricing/)
- [API Keys Dashboard](https://dash.speechischeap.com/keys)
- [Privacy Policy](https://speechischeap.com/privacy/)
- [Speech is Cheap](https://speechischeap.com/)

Licensed under the MIT License.
