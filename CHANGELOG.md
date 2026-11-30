# Changelog

## 0.5.0

- Added the `cancel_youtube_download` tool.
- `get_youtube_transcript` and `get_youtube_channel_details` also return a `pageUrl` for the saved result.
- Every tool now advertises a documented output schema and returns matching structured content.
- The Claude plugin manifest links the contact page for support and the MCP docs page for documentation.

## 0.4.0

- Added registry manifests for the Official MCP Registry, Glama, Claude Code and Gemini CLI.
- Added a Claude Code marketplace entry so the plugin installs by name.
- Added `lhm.plugin.json` for the LobeHub MCP marketplace.

## 0.3.0

- Removed the `get_youtube_community_images` tool.

## 0.2.0

- Renamed the comment tools to `download_youtube_comments`, `get_youtube_download`, `list_youtube_downloads`, and `get_youtube_download_file`.
- Added the `get_youtube_transcript` tool.
- Removed the cancel and restart tools.

## 0.1.0

- Added the remote YouTube Comments Downloader MCP server configuration.
- Added export lifecycle, file URL, channel details, and community images tools.
- Added OAuth 2.1 PKCE and existing API-key installation guidance.
