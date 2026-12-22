# Kling AI for Google Antigravity

> **🔥 Now Supporting Kling 4.5 Preview (Members & Non-Members)** — Single-shot **3–45s cinematic video** with **16K-token prompt adherence**, **native multilingual dialogue, lip-sync, stereo music & SFX**, **480p Draft Mode → 1080p Final upgrade**, **first/last-frame I2V**, and **multi-image reference** (where enabled in live `who_am_i`). Also includes **Kling Image 4.0**, **Kling 4.0 Omni-Ref**, **Kling Audio 1.0**, and **Motion Control**.

Create images, videos, and audio from Antigravity chat with your Kling AI Global account. The plugin includes a connection to Kling's remote MCP server and four Skills for image generation, video generation, audio generation/editing, and managing subjects and tasks.

Creative requests first discover the complete tool declarations and remote workflow catalog, including text-only plans. Search misses, truncated results and incomplete declarations pause routing instead of enabling local fallback.

## Quick start

Kling AI is listed in the [Antigravity Partner Marketplace](https://antigravity.google/docs/marketplace/?plugin=kling-ai#browse-marketplace-plugins). In the Antigravity CLI, install it with `agy plugin install kling-ai@antigravity-plugins-partners`. Marketplace installation requires an active `agy` sign-in session.

To install directly from GitHub and have Antigravity connect the plugin, paste this prompt into its chat.

```text
Help me install the Kling AI plugin for Google Antigravity. Run:

agy plugin install https://github.com/klingai-dev/antigravity-plugin

Confirm that the plugin is enabled and that its `kling-ai` MCP server uses https://kling.ai/mcp/plugin. Then guide me through signing in to my Kling AI Global account in the browser.

After I authorize access, verify the connection with a read-only check of my available models and credit balance. Once the check succeeds, let me know I’m ready to create with Kling AI.
```

### 1. Install the plugin

If you have the Antigravity CLI (`agy`), run this in your terminal.

```bash
agy plugin install https://github.com/klingai-dev/antigravity-plugin
```

To review a local checkout, run `agy plugin install .` from the repository root, then run `agy plugin list` to check that Kling AI is enabled.

For a manual install, download or clone the repository and place the plugin folder in one of these locations. The plugin's `plugin.json` should be at the top level of that folder.

- **One workspace** — `.agents/plugins/kling-ai/` under your workspace root.
- **All workspaces** — `~/.gemini/config/plugins/kling-ai/`.

Reload Antigravity after a manual install. See [Antigravity's plugin installation guide](https://antigravity.google/docs/plugins/).

If you already use the [Claude Code plugin](https://github.com/klingai-tech/claude-plugin#antigravity-cli), `agy plugin import claude` can import the plugins from that profile. Choose one Kling AI installation and authorize it in Antigravity.

### 2. Sign in to Kling AI

- **Antigravity app** — Open **Customizations → Installed → MCP Servers**, find the Kling AI server, and click **Authenticate** if prompted.
- **Antigravity CLI** — Start an interactive session with `agy`, follow the browser sign-in prompt when the server connects, and use `/mcp` to check its status.

Sign in to your Kling AI Global account in the browser and approve access. If Antigravity asks for an authorization code, enter it in its authorization dialog. [Kling AI Global](https://kling.ai/)

The plugin already configures `https://kling.ai/mcp/plugin` in [`mcp_config.json`](mcp_config.json). OAuth handles sign-in without an API key. If you already connected Kling manually, keep just one Kling connection active. [Kling MCP & CLI guide](https://kling.ai/app/mcp/guide) · [Antigravity MCP authentication](https://antigravity.google/docs/mcp/#authenticate-a-server)

For a manual MCP connection, [check the Antigravity mcp_config.json example for your region](https://klingai-developers.github.io/kling-ai-mcp/antigravity.html). If you use the plugin, go straight to the connection check.

### 3. Verify the connection and create something

Start a chat in Antigravity and try this read-only check.

> Use Kling AI to show my available models and credit balance. Don't generate anything.

Once Antigravity returns your models and balance, try a generation prompt.

> Prepare a video of waves breaking against a rocky coast at sunrise with Kling 4.5 Preview. Show me the settings and wait for my approval before generating.

Generation uses your Kling credits. Review the model, duration, resolution, and any credit estimate before approving. Kling returns a generation ID that you can use to check progress later. When the task succeeds, open the result in Antigravity or follow the media link it returns.

If Kling is missing, check that the plugin is enabled under **Customizations → Installed** or run `agy plugin list` in your terminal. If Kling is listed but disconnected, reopen its authentication flow and confirm you signed in with your Global account.

### Gemini CLI

This repository also provides the official Gemini CLI extension for Kling AI Global via [`gemini-extension.json`](gemini-extension.json). Install it in your terminal:

```bash
gemini extensions install https://github.com/klingai-dev/antigravity-plugin
```

Start Gemini CLI, then run `/mcp auth kling-ai-global-plugin` to authorize your Global account. Run `/mcp` to check the connection. Generation uses credits from the Global account. For China accounts, install from the `cn` branch (`gemini extensions install https://github.com/klingai-dev/antigravity-plugin --ref cn`).

## Skills

- [Kling AI](skills/kling-ai/SKILL.md): routing, subjects, voice library, motion library, uploads, credits, tasks, audio stem downloads, and account switching.
- [Image generation](skills/kling-ai-generate-image/SKILL.md): prompt writing, image creation and reference editing, including Kling Image 4.0 Series Mode when available.
- [Video generation](skills/kling-ai-generate-video/SKILL.md): prompts and storyboards, Kling 4.5 Preview (`kling-video-v4_5_preview`, live `who_am_i` defaults: `1080p` + `30s` for members, `480p` + `10s` for non-members, plus 480p-to-1080p `draft_to_final_video` upgrades where supported), Kling 4.0 and Kling 4.0 Flash model selection, HDR, multimodal references and video modification (`omni_ref_video`, including `VOICE_ID` audio inputs where declared), and motion control.
- [Audio generation](skills/kling-ai-generate-audio/SKILL.md): Kling Audio 1.0 text-to-audio (`fast` and `pro`), professional `audio_edit`, voice slot binding, and MP3/WAV single-file or four-track stem ZIP downloads (rolling out gradually by account).

## More prompts

- **Text-to-Video (`Kling 4.5 Preview`)** — “Use Kling 4.5 Preview to create a cinematic explainer on the ancient Egyptian pyramids with narration, music, and SFX.”
- **Image-to-Video UGC (`Kling 4.5 Preview`)** — “Use Kling 4.5 Preview to turn my uploaded outfit photo into a natural, realistic UGC video in a modern home.”
- **Reference Video (`Kling 4.0 Omni-Ref`)** — “Use Kling 4.0 Omni-Ref with my reference video to recreate the viral Chinese Celestial Palace aesthetic and keep its BGM.”
- **Elements Story MV (`Kling 4.0 Omni-Ref`)** — “Use Kling 4.0 Omni-Ref with Girl A and Girl B from my Kling Elements to create a cohesive Japanese story music video.”
- **Image (`Kling Image 4.0`)** — “Use Kling Image 4.0 to create 3 cinematic concept stills for a claymation explainer on Odysseus's journey.”
- **HDR video** — “Prepare a five-second, 1080p HDR video with Kling 4.0. Neon signs reflect off a rain-soaked street as the camera slowly moves forward. Show me the settings before generating.”
- **Multi-track audio** — “Browse my Kling voice library, then prepare a Kling Audio 1.0 pro-mode radio intro with gentle piano music so I can download the four-track stem ZIP.”
- **Reusable subjects** — “List my Kling Elements and show me the details of the one I select.”
- **Task status** — “Check Kling generation ID `<generation-id>` and show me the result when it is ready.”

The available models, reference media, and settings are determined strictly by your account's live `who_am_i` response (server authority) and the selected model. When no remote workflow is active and you leave the video model open, any account whose live `who_am_i` includes `kling-video-v4_5_preview` (both members and non-members) defaults to Kling 4.5 Preview with its live `who_am_i` defaults (`1080p` + `30s` for members; `480p` + `10s` for non-members) for pure text-to-video and single-first-frame or first+tail-frame image-to-video (`first_image` required), and defaults to Kling 4.0 for multi-image, video, audio/voice, or Element references, intermediate keyframes, HDR, or video modification (`480p` drafts upgrade to `1080p` via `draft_to_final_video` first). When `kling-video-v4_5_preview` is omitted from live `who_am_i` and the model is unspecified, the plugin automatically falls back to a compatible model in live `who_am_i` (such as Kling 4.0 or Kling 4.0 Flash). If a requested model or higher-tier setting (such as `kling-video-v4_5_preview` omitted from `who_am_i`, or a non-member requesting `1080p`, `30s`/`31`–`45`s, or `draft_to_final_video` and hitting a live `who_am_i` cap or `AUTH.MembershipNeed`) is not available on your tier, the plugin presents two options—upgrade on `https://kling.ai/app/membership/membership-plan?r=26`, or use your account's live-supported `kling-video-v4_5_preview` settings (such as `480p`/`10s`) or a compatible model in live `who_am_i`. If you choose to prioritize speed or credit savings, ask for Kling 4.0 Flash (or an explicit `480p` draft on Kling 4.5 Preview) when available for your task.

## Data handling

Prompts, generation settings, reference media, and selected Element IDs are sent to Kling. Local files are uploaded only when needed through Kling's upload flow. Generation and subject storage run on the remote service. Content can contain personal information. Kling's [Privacy Policy](https://kling.ai/docs/privacy-policy) describes processing and retention based on service, business, and legal needs; it does not promise deletion of all data within 30 days. See also [Terms of Service](https://kling.ai/docs/user-policy). Support: support@kling.ai.

## Validation and reviewer testing

```bash
npm test
agy plugin validate --strict .
```

`npm test` checks the Antigravity manifest and starter prompts, version agreement, bundled PNG logo, `serverUrl` connection, four Skill identities, packaged links, and absence of Claude-only commands. `agy plugin validate --strict .` checks that the Antigravity CLI recognizes the manifest, Skills, and MCP configuration.

In Antigravity, install the plugin, authenticate, inspect the four Skills and Kling tools, and run read-only model, credit, and Element queries. Then request a five-second Kling 4.0 video, inspect the confirmation, approve with sufficient credits, and verify terminal task success and playable output. If the live model offers HDR, verify that the confirmation includes HDR and a compatible resolution. Repeat the task-status query to check that it only retrieves the original task.

## Source and format

The Skills track [Kling AI for Claude Code at `ed12ef8`](https://github.com/klingai-tech/claude-plugin/tree/ed12ef8524580c07d53aabde8eb8fd11dccf65ff/skills). Version 1.5.0 uses the [Antigravity plugin format](https://antigravity.google/docs/build-plugins/) and [native MCP configuration](https://antigravity.google/docs/mcp/). MIT license.

## Trademark & License Scope

Kling, KLING AI, 可灵 and related marks are trademarks of KLING AI Pte Ltd and
its affiliates. This license covers the plugin source in this repository only,
not the Kling AI service or its generated content.
