# Autoadify

The `autoadify` MCP server (https://mcp.autoadify.com/mcp) acts as the signed-in Autoadify user. On first use Gemini opens Autoadify sign-in in the browser (OAuth); the user approves Read, Generate and/or Publish. Needs an Autoadify Pro, Team or Enterprise plan. Docs: https://docs.autoadify.com/mcp/overview

## Rules

1. **Start with `list_channels`.** It returns each channel's id, status and posting
   rules (media required, max images, text length, extra fields such as
   `tiktok.privacyLevel`). Never guess channel ids. A channel with status
   `needs_reconnect` can't publish until the user reconnects it in Autoadify.
2. **Publishing is public and can't be undone from here.** Show the user the final
   text, channels and time, and get a clear yes before `create_post` without
   `draft: true`. If they haven't clearly approved publishing, save a draft
   (`draft: true`) for them to review in Autoadify.
3. **Only the user's own accounts, one post per request.** Don't mass-post, repeat
   the same post across many accounts to game reach, or post on a schedule the user
   didn't ask for.
4. **Generation costs credits.** Call `list_ai_models` and tell the user the cost
   before `generate_image` or `generate_video`.
5. **Times are ISO 8601.** Confirm the user's time zone before scheduling.

## Choosing a tool

| You want to | Use |
|---|---|
| See connected accounts and their rules | `list_channels` |
| Post now, schedule, or save a draft | `create_post` (`contentByPlatform` for per-platform text) |
| See or change what's scheduled | `list_posts`, `get_post`, `update_post`, `delete_post` |
| Post about store products | `list_products` (`postable: true` = in stock with a photo), `get_product` |
| Use an image or video from a link | `import_media`, then its id in `mediaIds` |
| Upload a local file | `create_media_upload`, PUT the file, `complete_media_upload` |
| Find existing media | `list_media`, `get_media` |
| Make an image or video | `list_ai_models`, then `generate_image` / `generate_video`, poll `get_generation` |

A post refused by Autoadify's content policy is marked failed with the reason on each
channel. Support: support@autoadify.com
