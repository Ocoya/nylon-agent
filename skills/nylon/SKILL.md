---
name: nylon
description: Nylon is one API for publishing to every social network (Instagram, TikTok, LinkedIn, X, YouTube, Threads, Bluesky, Facebook, Pinterest, Google Business, Mastodon, Discord, Telegram, Slack and more). Use this skill to publish, schedule, validate, edit, cancel and retry social posts, read each network's limits, connect accounts, and read and answer the social inbox, through the Nylon MCP server (https://mcp.nylon.dev), the REST API or the @nylon-dev/sdk client and CLI.
homepage: https://www.nylon.dev
---

# Nylon

Nylon publishes to social accounts and reports what each network did with the post. A **profile** is one connected account (a LinkedIn page, an Instagram business account, an X handle). A **post** is one payload addressed to one or more profiles; it has one **target** per profile, and each target has its own `status`, network post id, permalink and `error`. Nylon knows each network's limits, threads long captions where the network supports threads.

An API key belongs to one organization and reaches only its profiles.

## Connect

The tools come from the hosted MCP server `https://mcp.nylon.dev` (Streamable HTTP, JSON answers, no session).

- **API key:** send `Authorization: Bearer nylon_live_...`. Keys are made on the API page of the Nylon app, https://www.app.nylon.dev/api. Give agents their own key.
- **Local stdio:** `npx -y @nylon-dev/mcp` with `NYLON_API_KEY` set.
- **No MCP at all:** the REST API at `https://api.nylon.dev/v1` with the same key, or the typed client and CLI `@nylon-dev/sdk` (`npx -y @nylon-dev/sdk profiles`).

If no Nylon tools (`list_profiles`, `create_post`, …) are available, tell the user how to connect (above, or https://docs.nylon.dev/mcp/connect) instead of guessing.

## Hard rules

1. **Profile ids come from `list_profiles`.** Never invent or guess a profile, post, target or conversation id; use only ids a tool returned. Match the user's words ("our LinkedIn", "the X account") to a profile by network and name, and ask if two could match. A profile with `status: needs_attention` must be reconnected by its owner (`create_connection`) before it can post.
2. **Read the rules before writing.** Call `list_networks` for the networks you are posting to: character limits, media counts and sizes, which `post_type`s exist (Instagram and TikTok reels and stories), and which options each reads (`networks.pinterest.board_id`, YouTube `title`, privacy settings). Write a post that fits; don't learn the limit from a rejection.
3. **Validate when unsure.** `validate_post` takes exactly the `create_post` arguments and publishes nothing. Use it for long captions, threads, video, several networks at once, or anything the user will not see before it goes out.
4. **Publishing is public and final. Confirm first.** Unless the user clearly asked to publish now, show them the text, media and target accounts and get a yes. Nothing published can be unpublished and an inbox reply cannot be unsent; `cancel_post` only stops a post that has not gone out. `disconnect_profile` deletes the account's credentials: confirm it too.
5. **Read every target.** `create_post` publishes synchronously and returns a target per profile. A post can be `published`, `partially_published` or `failed`; report each network's result with its link or its `error.code` and `error.message`. Never say "posted" because the call returned.
6. **Never post twice.** If a `create_post` call timed out or its answer was lost, `get_post` or `list_posts` first; resend only with the same `idempotency_key`, which returns the original post instead of publishing again. To fix a partly failed post use `retry_post`, which sends only the targets that failed. Never re-run `create_post` for it.
7. **Per-network content goes in `networks`.** One base `text` and `media`, plus overrides keyed by network: `{"x": {"text": "short version"}, "instagram": {"post_type": "reel"}, "pinterest": {"board_id": "..."}}`. A Pinterest post needs a `board_id` from `list_profile_boards`. For an explicit thread use `thread` (one entry per part); `auto_thread` (on by default) splits an over-long caption on networks that thread.
8. **Media.** Pass public URLs that Nylon can fetch (or `{url, alt}`), in order, and check `list_networks` for each network's media counts and sizes. A file behind a signed or expiring link may be gone by the time a scheduled post sends: ask the user for a lasting public link. If an `upload_media` tool is offered, it copies a file into Nylon's storage for exactly this; it is not offered unless media hosting is on for the account.
9. **Scheduling.** `scheduled_at` is ISO 8601 with an offset (`2026-03-01T09:00:00Z`); convert the user's local time and say which time zone you used. `update_post` replaces content fields you send (text alone clears media you don't resend), so `get_post` first and send the whole content. `publish_now: true` sends a scheduled post immediately.
10. **Connecting accounts needs a person.** `create_connection` returns a `connect_url`; give it to the user to open and approve. An agent cannot connect an account by itself, and tokens never go through the tools.
11. **Inbox etiquette.** `list_messages` does not mark anything read; read the thread before replying, reply with `reply_to_conversation`, then `mark_read` once it is actually dealt with. In a group or channel a reply is visible to everyone.
12. **Errors.** Branch on `error.code`, not the message: `invalid_request` (fix the post; nothing was sent), `unauthorized` (bad or missing key), `payment_required` (a billing matter for the account owner, not a reconnect), `rate_limited` (wait, then try once more), `not_found`, `conflict` (for example retrying a post that was never attempted), `unsupported` (the network can't do this). Pass the message on in plain words.

## Typical flows

**Post now:** `list_profiles` → `list_networks` for those networks → draft, confirm with the user → `validate_post` if unsure → `create_post` → report each target's link or error.

**Schedule a campaign:** `list_profiles` → make sure every media URL is public and lasting → `create_post` with `scheduled_at` (one call per send time) → list what is scheduled with `list_posts` `status: ["scheduled"]`.

**What failed?** `list_posts` with `status: ["failed", "partially_published"]` → `get_post` → explain each failed target → offer `retry_post` (or a reconnect link for `reauthentication_required`).

**Repurpose one piece:** read the source → `list_networks` → one `create_post` with base text plus `networks` overrides (an X thread, a LinkedIn long post, an Instagram caption with hashtags) → validate → confirm → publish.

**Answer the inbox:** `list_conversations` with `unread: true` → `list_messages` → draft and confirm replies → `reply_to_conversation` → `mark_read`.

## Links

- MCP server: https://docs.nylon.dev/mcp/get-started
- Tools: https://docs.nylon.dev/mcp/tools
- REST API: https://docs.nylon.dev/api-reference
- SDK and CLI: https://docs.nylon.dev/sdk
- Support: support@nylon.dev
