<div align="center">

<a href="https://www.orchestor.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/wordmark-light.svg">
    <img alt="Orchestor" src="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/wordmark-light.svg" width="300">
  </picture>
</a>

<br><br>

**AI image, video and audio generation for apps, terminals and agents.**

One account and one job API for text-to-video, image-to-video, AI image generation and text-to-speech — Seedance, Veo, Kling, MAGI-2, GPT Image 2, Nano Banana and more — from the web app, the REST API, the CLI, an MCP server or agent skills.

<br>

[![Website](https://img.shields.io/badge/Website-orchestor.io-111111?style=for-the-badge)](https://www.orchestor.io)
[![Docs](https://img.shields.io/badge/Docs-orchestor.io%2Fdocs-111111?style=for-the-badge)](https://www.orchestor.io/docs/en)
[![API](https://img.shields.io/badge/API-%2Fv1-111111?style=for-the-badge)](https://www.orchestor.io/docs/en/rest-api)
[![Changelog](https://img.shields.io/badge/Changelog-new_models-111111?style=for-the-badge)](https://www.orchestor.io/en/changelog)

[Website](https://www.orchestor.io) · [Docs](https://www.orchestor.io/docs/en) · [API](https://www.orchestor.io/docs/en/rest-api) · [CLI](https://www.orchestor.io/docs/en/cli) · [MCP](https://www.orchestor.io/docs/en/mcp) · [Pricing](https://www.orchestor.io/pricing) · [Changelog](https://www.orchestor.io/en/changelog) · [日本語](https://github.com/orchestor-inc/.github/blob/main/profile/README.ja.md)

</div>

---

## Made with Orchestor: AI video and image generation examples

<table>
<tr>
<td align="center" valign="top" width="33%"><a href="https://www.orchestor.io/media/changelog/magi-2.mp4"><img src="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/magi-2.jpg" width="260" alt="Video generated with MAGI-2 in Orchestor: a bird perched on a person's arm"></a><br><b>Video with audio</b><br><sub>MAGI-2 · start and end frames</sub></td>
<td align="center" valign="top" width="33%"><a href="https://www.orchestor.io/media/changelog/seedance-2-5.mp4"><img src="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/seedance-2-5.jpg" width="260" alt="Video generated with Seedance 2.5 in Orchestor: a person on a peak above the clouds"></a><br><b>Text and image to video</b><br><sub>Seedance 2.5</sub></td>
<td align="center" valign="top" width="33%"><a href="https://www.orchestor.io/media/changelog/nano-banana-2-1.mp4"><img src="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/nano-banana-2-1.jpg" width="260" alt="Paper-craft mountains and a wooden figure generated with Nano Banana 2.1 in Orchestor"></a><br><b>Image generation and editing</b><br><sub>Nano Banana 2.1</sub></td>
</tr>
</table>

<p align="center"><sub>Click a clip to watch it. New models land in the <a href="https://www.orchestor.io/en/changelog">changelog</a>.</sub></p>

## Why Orchestor? One API for AI video, image and speech models

- **One API for many models.** Image, video and speech models behind the same auth, the same async job and the same result URL.
- **Every surface runs the same job.** Start in the web app, script it with the REST API or `orc`, or hand it to your coding agent through MCP and skills.
- **Built for agents.** A hosted MCP server, installable agent skills, `llms.txt` and an OpenAPI spec, so Claude Code, Codex and Cursor can generate media without glue code.
- **Pay with credits.** One monthly credit balance across models. See [pricing](https://www.orchestor.io/pricing).

## Ways to use it: web app, REST API, CLI, MCP server and agent skills

| | Best for | Start |
| :--- | :--- | :--- |
| **Web app** | Making images, video and voiceovers in the browser, plus Canvas workflows | [orchestor.io](https://www.orchestor.io) |
| **REST API** | Adding generation to your own product (`https://api.orchestor.io/v1`) | [API docs](https://www.orchestor.io/docs/en/rest-api) |
| **CLI** | Generating from a terminal, scripts and CI | `curl -fsSL https://orchestor.io/install \| sh` |
| **MCP server** | Claude Code, Codex, Cursor, ChatGPT and other MCP clients | `https://mcp.orchestor.io/mcp` |
| **Agent skills** | Teaching your coding agent how to generate and edit media | `npx skills add orchestor-inc/skills` |

## Quick start: generate AI video and images from your agent, API or CLI

### Give your coding agent one prompt

Paste this into Claude Code, Codex or Cursor:

```text
Install the Orchestor skills with `npx skills@latest add orchestor-inc/skills`, connect the
Orchestor MCP server at https://mcp.orchestor.io/mcp, sign in, then generate a red cube on a
white background and give me the URL when the job finishes.
```

Claude Code users can add the MCP server directly:

```bash
claude mcp add --transport http orchestor https://mcp.orchestor.io/mcp
```

### Call the API

```bash
curl --request POST https://api.orchestor.io/v1/image-router/generate \
  --header "Authorization: Bearer $ORCHESTOR_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: $(uuidgen)" \
  --data '{"model":"gpt-image-2","prompt":"A red cube on a white background","mode":"async"}'
```

The response carries `status_url` and `result_url` for the job. [API quickstart →](https://www.orchestor.io/docs/en/rest-api/getting-started)

### Use the CLI

```bash
curl -fsSL https://orchestor.io/install | sh
orc auth login
orc creative image generate --model gpt-image-2 --prompt "A red cube on a white background" --wait
```

## Open source: AI video generation CLI, agent skills and Claude Code plugin

| Repository | What it is |
| :--- | :--- |
| [**cli**](https://github.com/orchestor-inc/cli) | `orc`, the Orchestor CLI: releases, install script and issue tracker |
| [**skills**](https://github.com/orchestor-inc/skills) | Agent skills for image, video and audio generation, installable with `npx skills` |
| [**orchestor-plugin**](https://github.com/orchestor-inc/orchestor-plugin) | Skills and the MCP connection packaged as one plugin for Claude Code and other coding agents |

## Resources

- **Docs:** [orchestor.io/docs](https://www.orchestor.io/docs/en) · [日本語](https://www.orchestor.io/docs/ja)
- **API reference:** [REST API](https://www.orchestor.io/docs/en/rest-api) · [OpenAPI spec](https://www.orchestor.io/openapi/spec3.json)
- **For agents:** [llms.txt](https://www.orchestor.io/llms.txt) · [MCP setup](https://www.orchestor.io/docs/en/agent-setup)
- **Changelog:** [orchestor.io/changelog](https://www.orchestor.io/en/changelog)
- **Support:** [Report a CLI bug](https://github.com/orchestor-inc/cli/issues) · [Contact](https://www.orchestor.io/contact) · [Security](https://github.com/orchestor-inc/cli/blob/main/SECURITY.md)

---

<div align="center">
<sub><a href="https://www.orchestor.io">Orchestor</a> — AI image, video and audio generation. <a href="https://github.com/orchestor-inc/.github/blob/main/profile/README.ja.md">日本語で読む</a></sub>
</div>
