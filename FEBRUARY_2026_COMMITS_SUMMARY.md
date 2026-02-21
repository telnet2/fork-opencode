# February 2026 Commits Summary

**Total commits:** 50 (non-merge)

## Releases
- **v1.2.9** and **v1.2.10** were released

## Features
- **Reasoning summaries**: Show/hide reasoning summaries in the app
- **List all sessions**: Added experimental support for listing all sessions (#14038)
- **Zen lite**: Work-in-progress on a "zen lite" mode
- **Custom scroll view**: Work-in-progress custom scroll view for the app

## Bug Fixes
- **App**: Fixed double-border on share button, session review re-rendering too aggressively, auto-scroll staying pinned on todos/questions/perms, large text paste locking the main thread, terminal issues, patch tool rendering
- **Desktop**: Restored settings header mask, sidecar argument fix (`-i`), skip sidecar spawn for localhost server
- **CLI**: Fixed missing plugin deps causing TUI black screen (#14432)
- **UI**: Preserved URL slashes for root workspace, show full turn duration in assistant meta
- **Snapshot**: Respect info exclude in snapshot staging (#13495)
- **GitHub**: Support variant in GitHub action and opencode GitHub run (#14431)
- **MCP**: Added missing id/sessionID/messageID to MCP tool attachments
- **SDK**: Build to `dist/` instead of `dist/src`
- **Web**: Corrected config import path in Korean enterprise docs
- **structuredClone**: Fixed issue from structuredClone addition by using unwrap (#14359)

## Performance
- Adopted `structuredClone` over remeda's clone (#14351)
- Removed unnecessary deep clones from session loop and LLM stream (#14354)
- Cached platform binary in postinstall for faster startup (#14396, #14467)

## UI Tweaks
- Multiple spacing and styling refinements to the session feed
- Toned down reasoning emphasis
- Stabilized collapsible chevron hover, nudged edited files chevron
- Better sound effect disabling UX

## CI / Infrastructure
- Temporarily disabled auto-assigning issues to rekram1-node
- Desktop: publish betas to a separate repo (#14376) with a beta icon
- Merged test files into a single file (#14366)

## Documentation
- Added Bangla README translation (#14331)
- Clarified tool name collision precedence (#14313)
