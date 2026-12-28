# 04: Clean up a YouTube channel

**Persona:** Creator / agency operator
**Time:** 5 minutes
**Code:** none. You prompt your AI tool over MCP.

## What you'll build

A tidy channel: clearer titles, and every video in the right playlist. It works on all videos of the channel, also ones you did not post through SociaHive.

## Prerequisites

- An MCP client connected to SociaHive. See the [MCP setup guide](https://docs.sociahive.com/setup-guide).
- A YouTube channel connected in SociaHive.

## The prompt

Paste this into Claude / ChatGPT / Cursor:

> Help me clean up my YouTube channel in SociaHive.
>
> 1. List my latest 25 videos and my playlists.
> 2. Show me a table: current title, a clearer title (under 70 characters), and the playlist it belongs in. Suggest new playlists only when none fits.
> 3. Wait for my OK, or my changes, before you edit anything.
> 4. Then update the videos I approved and add each one to its playlist.
> 5. Finish with a list of what changed and the video links.
>
> Do not change the visibility of any video.

## What the AI does under the hood

```
1. list_youtube_videos       → titles, links and visibility, newest first
2. list_youtube_playlists    → the playlists you already have
3. update_youtube_video      → once per approved video, only the fields that change
4. add_to_youtube_playlist   → by playlist title; a title no playlist has creates it
```

Steps 3 and 4 change your live channel as soon as they run, so keep the "wait for my OK" line in the prompt.

## Variations

| Tweak | Add to your prompt |
|---|---|
| Older videos | "Continue with the next page of videos" |
| Tags too | "Also suggest up to 8 tags per video." New tags replace the ones a video has, and the list does not show the old ones |
| Retire old videos | "List videos about discontinued products, and after my OK set them to unlisted" |

## From the terminal

The same steps with the [`sociahive` CLI](https://www.npmjs.com/package/sociahive), version 0.5.0 or later:

```bash
sociahive youtube videos --limit 25
sociahive youtube update <video id> --title "A clearer title"
sociahive youtube playlist-add <video id> --playlist "Tutorials"
```

## Cost

- **0 SociaHive AI credits.**
- Your AI tool's own usage, as your AI provider bills it.
- Up to 30 video edits and 50 playlist additions a day, and one request per tool call against your [rate limits](https://docs.sociahive.com/rate-limits).
