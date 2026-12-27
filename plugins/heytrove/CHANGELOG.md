# Changelog

## 1.1.11: Saves only when you ask

- Trove no longer reviews a session at the end of a task, and no longer adds or offers notes on its own. A manuscript changes only when the user asks to save something. A manuscript set to update automatically now only skips the confirmation step after that request.
- Claude says a note was saved only when the write succeeded.
- When the plugin reports a missing topic to a book's author or to Trove, it now says so.
- The onboarding runs only when the user asks for it, after Claude says what it reads and sends.
- README: new section on the connector tools that delete, send, share, or change access, and a description of the onboarding report under Privacy.
- Description, README and skill description now say that saving happens on request.
- Fix: the setup check looked for an MCP server called `trove`; it has been `heytrove` since 1.1.7.

## 1.1.10: Reading without sessions

- The skill and the subagents no longer open or close a reading session. They read with `get_table_of_contents` and `read_items`, and no longer call `start_access_session` or `complete_access_session`.
- Because no session is opened, the plugin no longer sends a research topic for your reading.
- This works with the current server, which accepts a read without a session, and with a server that no longer has the two session tools.

## 1.1.8: Listing text built on session knowledge

- New description, README opening and keywords, from the Trove Principles Board and Trove Strategy Part I: knowledge is created in sessions with agents; Trove captures it into living books and gets it to every agent that needs it. "One learns. Everyone knows."
- The README explains what happens in a session (capture, deliver, keep it living), then personal use and team use. "Try it" now starts with keeping a manuscript from your sessions.
- New README section, "Why not a second brain or a Git repo?": how Trove compares with note vaults, Git repos and homemade scripts on capture, upkeep, retrieval, tooling, sharing and agent coverage.
- The `trove` skill description now also triggers before non-trivial work in an area with saved know-how, on a correction or decision worth keeping, and at task end for capture, not only on research questions.
- Plans section names Personal, Pro and Team, and says anyone can publish to the marketplace.

## 1.1.7 — MCP server renamed to heytrove

- Rename the bundled MCP server from `trove` to `heytrove` in `.mcp.json`. The Claude directory flagged the name `trove` because it resembles another organization's listing while pointing at a different URL. The URL is unchanged: `https://heytrove.ai/api/v1/mcp`.
- Tool references in the skill and agents now read `heytrove:<tool>`.

## 1.1.6 — New plugin name and directory display name

- Rename the plugin from `trove-cowork` to `heytrove` (folder `plugins/heytrove`). Agents namespaced by the host are now `heytrove:librarian` and so on.
- Change the directory display name from "Trove" to "Trove — Knowledge for agents". The Claude directory refused 1.1.5 because "Trove" matches another organization's plugin name. The new name matches the Trove MCP connector listing.

## 1.1.5 — No summary box after answers

- Answers end right after the answer. The boxed Trove summary (Read, Learned, How it helped, Worth remembering) is removed. Inline page citations stay, so every claim can still be checked.
- The Locked content upgrade box stays and is the only element that may follow an answer.

## 1.1.4 — Specialist workflows across plugin hosts

- Keep the four native Claude agents in the plugin bundle and add direct execution when ordinary Claude chat has no Agent tool.
- Add four equivalent OpenAI skills with role instructions and capability-aware delegation for Work/Codex, plus direct execution when delegation is unavailable.
- Preserve the submitted OpenAI 1.1.3 demo URL and email-notification caveat; do not regress to the older source manifest.
- Keep version checks, page citations and host confirmations in every workflow.

## 1.1.1 — Directory listing metadata

- Set the directory display name to Trove and bundle the square listing icon inside the plugin.
- Name the publisher heytrove.ai (author and marketplace owner), so it cannot be confused with other listings named Trove.
- Declare privacy, support, documentation and terms URLs explicitly for the directory preview.
- Remove the outdated downloadable ZIP fallback and describe the current disconnect flow accurately, in the README and in the setup skill.

## 1.1.0 — Page-level writes, undo, delete, shelves, manuscripts

- The connector now has 38 tools (20 new). The skill's tool table maps each one to the agent that calls it.
- **book-writer** picks the smallest write: `append_item_pages` to add content (no version needed), `put_item_page` to replace one page (with `expectedVersion`), and `put_item_content` only to restructure. Manuscript entries are appended or merged into one page instead of rewriting the whole book.
- **book-writer** also handles undo (`list_item_versions`, `restore_item_version`), deletes (`delete_items`, only after the user confirms the exact books; `unsubscribe_marketplace` for marketplace books), shelves (`list_shelves`, `get_shelf`, `create_shelf`, `update_shelf`, `delete_shelf`, `add_to_shelf`, `remove_from_shelf`) and manuscripts (`list_manuscripts`, `create_manuscript`, `update_manuscript`, `archive_manuscript`). A preview book (`version: null` with `versionWithheld`) is reported as not editable.
- **item-reader** records an in-book gap with `report_gap { aboutItemId, aboutSection }` when a book it read with full access lacks the sub-topic the user needed (never on a Pro preview).
- **librarian** handles reader requests on the user's own books (`list_book_gaps`, `resolve_book_gap`, `restore_book_gap`).
- **item-reader** and **book-enricher** pass the `start_access_session` id as `sessionId` on every read, so reads are recorded under the research session.
- **book-enricher** can set the book's `outcomes` list.
- The skill has a library-management route table (undo, delete, shelves, manuscripts, reader requests).

## 1.0.0 — Trove

- First release under the Trove name. This plugin succeeds `candlekeep-cowork` 0.7.2; behaviour and workflow are unchanged.
- Plugin renamed to `trove-cowork`, skill to `trove`, setup skill to `trove-setup`. Sub-agents are addressed as `trove-cowork:<agent>`.
- The bundled connector is now the `trove` server at `https://heytrove.ai/api/v1/mcp`, so tools are called as `trove:<tool>`.
- All links point at `heytrove.ai`; support is `support@heytrove.ai`.
- The skill states once that CandleKeep is the former name of Trove, so a user who says "CandleKeep" still reaches it.
- The skill's tool inventory is a table of tool → calling agent, so a new server tool is one row.
- Plan limits are no longer quoted as numbers in the skill or README (they differ by pricing cohort); the agent relays the limit the server returns.
- Home repository is now `CandleKeepAgents/trove-mcp`.
