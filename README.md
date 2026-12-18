# Amazon listing image and video MCP server (Amazon Agent Iris) by Kuudo

Create Amazon listing images and product video from live catalog data, real product references, Amazon rules, and secure, human-approved workflows.

[![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-8A2BE2?style=flat-square)](https://modelcontextprotocol.io/) [![Registry](https://img.shields.io/badge/MCP%20Registry-io.github.KuudoAI%2Famazon--agent--iris--mcp-blue?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.KuudoAI%2Famazon-agent-iris-mcp&version=latest) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE) [![Community](https://img.shields.io/badge/Kuudo-community-D97757?style=flat-square)](https://github.com/KuudoAI/community)

Product page: https://www.kuudo.com/features/amazon-agent-iris/ · Docs: https://www.kuudo.com/docs/amazon-agent-iris/ · Pricing: https://www.kuudo.com/pricing.md

## Connect

### Managed MCP

Add `https://iris.kuudo.com/mcp` as a remote HTTP server in your AI client. Approve Kuudo sign-in in the browser and choose the intended organization.
Read `skill://amazon-product-image/SKILL.md` or `skill://amazon-video/SKILL.md` through MCP resources or `read_resource`. Check `server_status` for provider access before generating media. Keep provider keys in secure client settings.

[Connection steps](https://www.kuudo.com/docs/managed-mcp/iris/) · [Choose a workflow](https://www.kuudo.com/agents.md)


Community uses [Managed MCP](https://www.kuudo.com/docs/managed-mcp/). Pro supports Managed MCP or Private Cloud.

### Private Cloud

Use the connection details from your Kuudo dashboard.

```json
{
  "mcpServers": {
    "amazon-agent-iris-mcp": {
      "url": "https://<your-host>/mcp",
      "headers": {
        "Authorization": "Bearer <your Kuudo API key>"
      }
    }
  }
}
```

Replace `<your-host>` with the hostname of your deployment and the bearer value with your Kuudo API key.

A tool may document a provider credential of its own. That is separate from the bearer above, it belongs to the service the tool calls, and the tool's own entry says so.

## What this repository is

This repository holds registry metadata and a catalog-only stub. Live execution runs in your Kuudo deployment. The server source is not published. The stub in `src/` answers `tools/list` with the catalog below, serves the same catalog as one resource (`kuudo://catalog/tools.json`), offers one prompt (`connect`) carrying the setup guidance, and returns an error with that guidance on any call, so registries and clients can inspect the surface without any access to Amazon.

### Inspect the catalog locally with Docker

The image runs the same catalog-only stub over stdio. It is not the live server.

```bash
docker build -t amazon-agent-iris-mcp .
docker run -i --rm amazon-agent-iris-mcp
```

Point a client at it with a stdio entry:

```json
{
  "mcpServers": {
    "amazon-agent-iris-mcp-catalog": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "amazon-agent-iris-mcp"]
    }
  }
}
```

## Tools

13 tools, read from a running instance of this server. Four of the thirteen mirror the MCP resource and prompt methods, and two more are onboarding and server health. The remaining seven generate images, preflight and create Omni video, hand back image-upload URLs, and track video requests. Video creation includes edits and extensions of owned Iris videos.

Each tool carries the argument schema the live server publishes, so a client can inspect the full call signature here before it connects to your deployment.

<details>
<summary>Every tool (13)</summary>

| Tool | Access | What it does |
| --- | --- | --- |
| `start_here` | read | Call this FIRST to understand how to use this image and video generation server. Returns workflow documentation for: - Available tools - HTTP image uploads - Editing photos - Long-running, resumable video generation - Generating new images - Downloading results |
| `generate_image` | write | Generate or edit images with **Google Gemini** (Nano Banana) from natural language instructions. Output is JPEG: the Google Interactions API currently supports only image/jpeg for the requested output MIME type. Output format is not selectable; output_name controls the base filename only. PNG reference images are accepted. For OpenAI GPT Image 2.5, use the sibling `generate_openai_image` tool. For **Amazon / Seller Central** listing images and A+ Content or Brand Story module images, FIRST read the `skill://amazon-product-image/SKILL.md` resource (via `read_resource`) for the marketplace image-compliance rules and A+ module sizes, then generate/audit against them. ## CHARACTER CONSISTENCY Use public image handles for character-consistent image generation: ``` generate_image( input_images=["agent-iris://images/550e8400-e29b-41d4-a716-446655440000"], mode="generate", prompt="PRESERVE EXACTLY: character's facial features. NEW: Professional headshot...", model="gemini-3-pro-image" ) ``` Explicit generate mode uses the image handle as conditioning rather than an edit source. ## EDITING AN EXISTING IMAGE For local bytes, upload with POST /images first, then pass the returned handle. For a public hosted image, pass the HTTPS URL directly: ``` generate_image( input_images=["https://example.com/source.jpg"], mode="edit", prompt="Change the background to a beach sunset" ) ``` ## ITERATING ON A RESULT (high-fidelity chained edit) — PREFERRED Every generate/edit response returns an `interaction_id`. Pass it back to refine the SAME image while preserving the rest of the composition — no need to re-send the source. This beats re-editing from bytes for edit fidelity: ``` generate_image( interaction_id="v1_Chd...", # from the previous response prompt="Recolor the mug to beige. Change nothing else." ) ``` TTL: ~55 days (paid) / 1 day (free). ## COMPOSITING (Person from image A into scene B) Use multiple references with generate mode: ``` generate_image( input_images=["agent-iris://images/550e8400-e29b-41d4-a716-446655440000", "gemini://files/beachRef"], mode="generate", prompt="Place character from image 1 into the beach scene from image 2..." ) ``` ## OPERATION PRESETS Use operation="icon", "pattern", "diagram", "storyboard", or "photo_repair" for strict defaults around model, aspect ratio, and prompt framing. ## Mode Auto-Detection: - interaction_id → EDIT mode - operation="photo_repair" → EDIT mode - operation="icon"/"pattern"/"diagram"/"storyboard" → GENERATE mode - operation="general" with one input image → EDIT mode - Multiple input images or pure prompt → GENERATE mode Returns both MCP image content blocks and structured JSON with metadata. The structured result reports each requested image in `submissions` (status `returned`, `failed` or `unknown`; never resubmit automatically on `unknown`) and sets `incomplete` when Google cut a response short. |
| `generate_openai_image` | write | Generate images with **OpenAI GPT Image 2.5** via the Responses API. The additive OpenAI provider, sibling to `generate_image` (Google Gemini). Send your OpenAI key as `Authorization: Bearer <key>` — the tool name implies the provider. Iterate on a result with `previous_response_id` (OpenAI's analog of Gemini's `interaction_id`). `OPENAI_IMAGE_MODEL` selects Flare or Sunburst server-wide; callers cannot choose a model. |
| `create_upload_url` | write | Create the expiring signed URL needed to upload LOCAL image bytes. Use this when you have an image on disk (or raw bytes) to feed into image generation: call this tool, then HTTP ``POST`` the bytes to the returned ``upload_url`` (no auth header needed — the URL's signed token authorizes it). The upload responds with a ``agent-iris://images/{id}`` handle to pass in the matching image tool's ``input_images``. Hosted http(s) image URLs do NOT need this — pass them to the image tool directly. |
| `server_status` | read | Return server diagnostics for build, auth, models, storage, uploads, resources, and health. `build.sha` identifies the running deployment (AGENT_IRIS_BUILD_SHA baked into the image, or the source checkout's git HEAD); compare it against the commit you expect before debugging behavior. Machine-readable video constraints and partial output estimates are under `models.video.capabilities`; each model's `usd_per_second` maps supported resolutions to approximate video-output-only estimates; null means unavailable, not free. |
| `validate_video_plan` | read | Validate the same rules and source inputs as ``generate_video`` and estimate the paid-tier cost without creating an operation or submitting a generation to Google. `errors` lists every broken rule at once (generate_video stops at the first), so fix them all before resubmitting; input handles are resolved only once the rules pass. Public image URLs may be fetched to verify they resolve to a bounded image. |
| `generate_video` | write | Generate video from text, subject references, an image, or first/last frames with Google Omni. Read `skill://amazon-video/SKILL.md` before planning. This Iris tool supports fresh clips and edits/extensions of owned Iris videos. Choose action and video for continuation, and explicitly request the edit or extension in the prompt. Stitching is external. Generation uses one paid creation request. Reuse recovery_id after a timeout; submission_unknown means Google may already have billed the request. Never start a new recovery ID automatically after an ambiguous submission. Completed videos have signed download URLs and agent-iris handles. Requested duration and dimensions are nominal; artifact duration is measured when available. |
| `get_video_status` | read | Probe one video operation (exactly one of `recovery_id` / `operation_name`). Inspects known output without repeating the creation POST. Collection can download the video in this call. Owner-scoped: only the submitting identity can see it. Pending results include `retry_after_seconds`. A `submission_unknown` result cannot guarantee recovery; do not submit again under a fresh ID automatically. |
| `list_video_operations` | read | List the video operations submitted with this key, newest first. Reads only the local operation store — no Google call. Use a listed `recovery_id` with `get_video_status` to resume or collect. |
| `list_resources` | read | List all available resources and resource templates. Returns JSON with resource metadata. Static resources have a 'uri' field, while templates have a 'uri_template' field with placeholders like {name}. |
| `read_resource` | read | Read a resource by its URI. For static resources, provide the exact URI. For templated resources, provide the URI with template parameters filled in. Returns the resource content as a string. Binary content is base64-encoded. |
| `list_prompts` | read | List all available prompts. Returns JSON with prompt metadata including name, description, and optional arguments. |
| `get_prompt` | read | Get a prompt by name with optional arguments. Returns the rendered prompt as JSON with a messages array. Arguments should be provided as a dict mapping argument names to values. |

</details>

## Set up your client
- [Activepieces Run Agent: Connect a Private MCP Server](https://www.kuudo.com/docs/quick-start/activepieces/)
- [Google Antigravity MCP Setup for Amazon Accounts](https://www.kuudo.com/docs/quick-start/antigravity/)
- [ChatGPT Skills: Create, Test and Share a Workflow](https://www.kuudo.com/docs/quick-start/chatgpt-skills/)
- [Connect Your Amazon Accounts to ChatGPT](https://www.kuudo.com/docs/quick-start/chatgpt/)
- [Connect Your Amazon Accounts to Claude](https://www.kuudo.com/docs/quick-start/claude-ai/)
- [How to Use Claude Skills on the Web and Desktop](https://www.kuudo.com/docs/quick-start/claude-app-skills/)
- [Claude Code MCP for Amazon Seller, Vendor and Ads](https://www.kuudo.com/docs/quick-start/claude-code-mcp/)
- [Connect Claude Cowork to Amazon Ads and Seller Data](https://www.kuudo.com/docs/quick-start/claude-cowork-amazon/)
- [Create and Install Claude Code Skills](https://www.kuudo.com/docs/quick-start/claude-skills/)
- [Install Codex Skills for a Project or User](https://www.kuudo.com/docs/quick-start/codex-skills/)
- [Codex MCP Setup for Amazon Data in the CLI and IDE](https://www.kuudo.com/docs/quick-start/codex/)
- [Cursor MCP Setup for Amazon Tools in mcp.json](https://www.kuudo.com/docs/quick-start/cursor/)
- [Grok Bot MCP Setup for Kuudo](https://www.kuudo.com/docs/quick-start/grok-bot/)
- [Hermes Agent MCP Setup for a Private Server](https://www.kuudo.com/docs/quick-start/hermes/)
- [How to Connect Amazon Ads to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-ads-to-chatgpt/)
- [How to Connect Amazon Ads to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-ads-to-claude/)
- [How to Connect Amazon Seller Central to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-seller-central-to-chatgpt/)
- [How to Connect Amazon Seller Central to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-seller-central-to-claude/)
- [How to Connect Amazon Vendor Central to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-vendor-central-to-chatgpt/)
- [How to Connect Amazon Vendor Central to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-vendor-central-to-claude/)
- [Lovable MCP Setup for Amazon Data](https://www.kuudo.com/docs/quick-start/lovable/)
- [Meta Muse MCP Setup for Kuudo](https://www.kuudo.com/docs/quick-start/meta-muse/)
- [n8n MCP Client Tool Setup for Amazon Ads](https://www.kuudo.com/docs/quick-start/n8n/)
- [Connect NanoClaw to a Private MCP Server](https://www.kuudo.com/docs/quick-start/nanoclaw/)
- [Connect the OpenAI Responses API to Amazon MCP](https://www.kuudo.com/docs/quick-start/openai-api/)
- [OpenClaw MCP Setup for a Private Amazon Server](https://www.kuudo.com/docs/quick-start/openclaw/)
- [Connect Perplexity MCP to Amazon Accounts](https://www.kuudo.com/docs/quick-start/perplexity/)

## Playbooks

Operator guides grounded in Amazon's own documentation, each with the artifact the agent produces:
- [Amazon A+ Content API for Publishing with Iris](https://www.kuudo.com/guides/amazon-a-plus-content-api/)
- [Amazon Replenishment API for Subscribe & Save](https://www.kuudo.com/guides/amazon-replenishment-api/)
- [Analyze Amazon SQP with ChatGPT or Claude](https://www.kuudo.com/guides/amazon-sqp-chatgpt-claude/)
- [Amazon Settlement Report: Reconcile Seller Payouts](https://www.kuudo.com/guides/amazon-settlement-report/)
- [Amazon Style Keywords: Choose the Right Field](https://www.kuudo.com/guides/amazon-style-keywords/)
- [Buy Box Win Rate: What Actually Moves It](https://www.kuudo.com/guides/seller-buy-box-win-rate-optimization/)
- [Amazon Listing Hijack: Detect It and Remove the Seller](https://www.kuudo.com/guides/amazon-listing-hijack/)
- [Amazon Listing Optimization: What to Fix First](https://www.kuudo.com/guides/amazon-listing-optimization/)
- [Amazon Listing Suppressed: Diagnose the Cause](https://www.kuudo.com/guides/seller-listing-suppression-diagnosis/)
- [Amazon Buy Box Eligibility: Recover the Offer](https://www.kuudo.com/guides/seller-buy-box-eligibility-recovery/)
- [How to Create Amazon Listing Images From Photos](https://www.kuudo.com/guides/seller-listing-image-regeneration-seeded/)
- [Amazon FBM Order Reports vs the All Orders Report](https://www.kuudo.com/guides/seller-fbm-orders-reports/)
- [Amazon Listing Audit Checklist: Preview Every Patch](https://www.kuudo.com/guides/seller-listing-agentic-audit-to-patch/)

## How it compares
- [Pixii Alternative for Amazon Listing Images](https://www.kuudo.com/compare/kuudo-vs-pixii/)

## Reads, writes, approvals

Read tools are safe to call freely. Write tools do work inside your deployment and never change anything on Amazon. Each tool's access is recorded beside it in `tools.json`.

## Kuudo

- Website: https://www.kuudo.com/
- Docs: https://www.kuudo.com/docs/
- Guides: https://www.kuudo.com/guides/
- Community, bugs, and questions: https://github.com/KuudoAI/community
- Roadmap: https://github.com/orgs/KuudoAI/projects
- Machine-readable: https://www.kuudo.com/llms.txt · https://www.kuudo.com/pricing.md

Generated from KuudoAI/marketing. Do not edit by hand; changes are overwritten on the next sync.
