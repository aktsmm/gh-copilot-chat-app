# Copilot CLI Release Sync (v1.0.129)

## Summary
- Source repository: github/copilot-cli
- Latest release: 1.0.129 (v1.0.129)
- URL: https://github.com/github/copilot-cli/releases/tag/v1.0.129
- Published at: 2026-12-18T16:21:21Z
- Previously synced tag: v1.0.128
- Releases replayed: 1
- Replay truncated: no

## Fallback Model List
- Default model: gpt-4.1
- gpt-4.1
- gpt-5.4
- gpt-5.4-mini
- claude-opus-4.7
- claude-opus-4.8
- claude-sonnet-5
- gemini-3.6-flash
- claude-opus-5
- grok-4.5
- grok-4.6
- gemini-3.7-flash
- gpt-6
- claude-opus-5.5
- gpt-6.1-sol
- gpt-6.2

## Model Changes Applied
### Added
- (none)
### Removed
- (none)
### Added upstream but not in the final list (needs review)
- (none)
### Mentioned only (not applied)
- (none)

## Releases With Model Changes
- (none)

## Replayed Releases
- v1.0.129

## Latest Release Notes (Excerpt)
- 2026-12-18
- - Save folder access for future sessions in the same repository with `/add-dir <dir> --save` or eligible permission prompts. View saved folders with `/list-dirs` and revoke access with `/remove-dir`.
- - Load project skills from `.copilot/skills/` and MCP servers from `.copilot/mcp-config.json` in trusted workspaces.
- - Disable built-in Computer Use by default when MCP sandboxing is enabled, and add `sandbox.computerUseBypass` (with managed settings and `/sandbox` dialog support) to opt in to running Computer Use unsandboxed.
- - When you switch accounts, sandbox settings and --no-sandbox warnings no longer reflect the previous account's policy.
- - Copilot CLI's built-in Node.js trust store no longer includes the eMudhra emSign Root CA - G1 root certificate
- - Load Agent Plugins skills that use Copilot-specific frontmatter fields, and warn about unknown fields instead of skipping the skill.
- - Ensure `/logout` clears the signed-out account's sandbox rules while keeping device-managed protections in place, even when the device policy can't be read.
- - Show actionable errors for malformed settings.json and warnings for invalid settings. Non-interactive runs now exit with an error instead of silently ignoring malformed JSON.
- - Programmatic tool calling handles MCP tools that return arrays or scalars and distinguishes an explicit JSON null from a missing result.
- - Copilot Fusion shows progress messages and tool activity while the timeline is collapsed, so you can see the context before answering a question.
- - Fix OAuth sign-in for Figma MCP and support custom callback paths via `auth.redirectPath` for remote MCP servers.
- - Tool search recognizes already-loaded MCP tools and reports when MCP servers are still starting instead of treating their tools as unavailable.
- - Prevent Copilot CLI from hanging or running out of memory when an MCP configuration points to an idle named pipe or a device file.
- - Show a sandbox policy hint when a PowerShell pipeline reports success despite a blocked file read.
- - Keep Anthropic prompt caching adaptive and show one-hour cache-write pricing where available, even when the CLI receives no experiment assignment.
- - Copilot Fusion tries another available model instead of failing a turn when the selected model isn't supported for your account.
- - With a BYOK Anthropic-compatible provider such as DeepSeek and thinking enabled, the turn that starts when a background shell command finishes no longer fails with `400 The content[].thinking in the thinking mode must be passed back to the API`.
- - Autopilot with Assisted Permissions directs you to interactive confirmation instead of asking you to approve in chat when a blocked action requires it.
- - PowerShell commands with ambiguous quoting or parsing now go through permission review instead of being automatically approved as read-only.
- - Assisted Permissions prompts for confirmation before deleting a remote Git branch or tag when it can't verify that the deletion is recoverable.
- - On macOS, the sandbox applies the most restrictive filesystem rule when multiple paths listed in your sandbox policy point to the same file.
- - On Windows, Deno commands in the Copilot CLI sandbox can download and cache remote modules without setting DENO_DIR.
- - After an interrupted managed MCP policy refresh, sending another prompt can recover the session without restarting once the policy is successfully applied.
- - Conversations with mislabeled image attachments no longer fail when switching to Claude or resuming a session with Claude.
- - Copilot Fusion runs fewer unnecessary repair passes by recovering valid review results that were previously discarded.
- - The Environments screen now explains when your organization's remote-control policy blocks registering or adding an environment.
- - Fix an “Access is denied” error when Copilot CLI launches PowerShell or Git inside a Windows AppContainer.
- - The suggested resume command now reflects the permissions active when you exit, without restoring permissions you turned off.
- - After you switch away from a session and return to approve a plan, Copilot implements it with the session model instead of the plan model.

_Generated by scripts/cli-release-automation.mjs. The content is derived only from
release metadata, so repeated runs against the same base branch and the same upstream
release list produce byte-identical output._
