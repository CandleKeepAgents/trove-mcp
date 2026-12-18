# Trove for Claude

**One learns. Everyone knows.**

Your team learns something new every day. But what one person teaches their AI never reaches the rest of the team. Trove gets every lesson to every agent that needs it.

Trove is a library your agents read while they work. Ask a question, and Claude finds the right books, reads the right pages, and answers with page citations you can check, instead of guessing.

## For you

- **Write your know-how once.** Save a decision, a correction or a better way into a book. Next time, Claude reads it instead of you explaining it again.
- **Your sources, cited.** The PDFs, ebooks and markdown documents you upload, read and cited page by page.
- **Expert books.** Add a book from the Trove marketplace and Claude follows it in the same answer.

Personal is free, and it never needs a team.

## For your team

- **One Team Library.** Share a book with your team, and every teammate's agent reads and cites it like their own.
- **Owned by the people who know.** The person who holds the know-how owns the book and keeps it current, with no Git or pull requests. Teammates suggest changes; the owner approves them.
- **Lessons that travel.** Add what you worked out in a session to a team book, and the next teammate's agent already knows it.

This is the Cowork sibling of our Claude Code plugin (`trove`). Same behaviour, adapted to Cowork's runtime. Trove was formerly called CandleKeep, and this plugin succeeds `candlekeep-cowork`.

---

## Install

**One step, from inside Claude.**

1. Open **Customize → Plugins → Add marketplace**.
2. Paste `CandleKeepAgents/trove-mcp` and confirm.
3. **Trove — Knowledge for agents** now appears in the plugin list — click **Install**.
4. Claude prompts you to sign in to Trove so the bundled connector can reach your library. Sign in with the same account you use on [heytrove.ai](https://heytrove.ai) and click **Authorize**.

That's it. Installing the plugin adds the skill, the four subagents, and the Trove connector together — no terminal involved. Click **Update** on the marketplace to pull later versions.

> Once the plugin is listed in Anthropic's plugin directory, steps 1–2 collapse into **Browse plugins**; marketplaces you added by hand keep working either way.

Don't have a library yet? [Create a free Trove account](https://heytrove.ai) and upload a few PDFs first. The plugin reads whatever is in your account, including books your team shares with you.

Illustrated walkthrough: <https://heytrove.ai/install?surface=cowork>

---

## How it works

The plugin ships three things that install together:

| Component | What it is |
|---|---|
| **`trove` skill** | The orchestrator. It activates automatically when you ask a research, citation, or "write me a doc" question, and delegates the actual work to the subagents. It doesn't do the searching or reading itself. |
| **Four subagents** | The specialists that do the work — each runs in its own context so long reading sessions don't crowd out your conversation. |
| **Trove connector (MCP)** | The bundled connection to `https://heytrove.ai/api/v1/mcp`, authorised with your account over OAuth. Every library action is a tool call against this server. |

The four subagents:

| Subagent | What it does |
|---|---|
| **librarian** | Finds books. Lists your library, browses the marketplace, subscribes to relevant listings, pulls tables of contents, and returns a short reading list of book ids + page ranges. Never reads pages. If nothing relevant exists, it reports the gap and can suggest a book worth adding. For books you wrote, it shows what readers are asking for. |
| **item-reader** | Reads the pages on that reading list, opens and closes the access session, and returns findings with citations to specific pages. If a book it read in full does not cover the sub-topic you needed, it tells the book's author as an abstracted topic, never your question. |
| **book-writer** | Creates and edits markdown books in your library — new knowledge docs, new chapters, single-page revisions, and updates to your manuscripts. It also undoes edits from version history, deletes books (after you confirm), and manages your shelves and manuscripts. |
| **book-enricher** | Cleans up thin metadata in the background: a book that came in as `scan_001.pdf` with no author and no table of contents gets a real title, author and TOC. |

A typical research turn: the skill orients itself with a library summary → spawns the **librarian** → hands its reading list verbatim to the **item-reader** → folds the findings into an answer that cites each book and page inline. Broad questions get split across several readers running in parallel.

Everything runs through the connector. Cowork has no shell and no filesystem, so there is no CLI to install and nothing written to your machine.

---

## Try it

The skill activates from plain language — no slash command needed. Concrete prompts to start with:

**1. Research a question against your own library**

> What does my library say about testing for SQL injection? Cite the pages.

The librarian picks the two or three books that actually cover it, the reader pulls the relevant pages, and you get an answer that cites each book and page inline, so you can verify every claim.

**2. Find and add a book from the marketplace**

> I need to get up to speed on Prisma. Check the Trove marketplace, add the best book, and summarise how it handles migrations.

The librarian browses community-published listings, subscribes to the best match, then reads it in the same turn. If nothing on the marketplace fits either, it records the gap so we know what to publish next.

**3. Write or update a knowledge document**

> Draft a knowledge doc called "On-Call Escalation Policy" covering our rotation and severity levels. Then add a section on paging escalation.

The book-writer creates the markdown item in your library, then edits it in place on the follow-up. Every save is versioned, so nothing is overwritten irrecoverably.

**More things that work**

> Is there a book on Kubernetes in the Trove marketplace? Add the best one to my library.

> Add what we just figured out to my "Building for Agents" manuscript.

> My library has a book called scan_001.pdf with no author. Clean up its metadata.

---

## Permissions you grant

When you authorize during install, the connector requests:

- **`library:read`** — list, search and read your items and their tables of contents.
- **`library:write`** — create new markdown items, edit existing ones, restore earlier versions, delete books you own (only after you confirm), manage shelves and manuscripts, and enrich metadata.
- **`marketplace:read`** — browse community-published listings.
- **`marketplace:write`** — subscribe to listings (a subscription counts against your plan's item limit) and remove them again.

Disconnect Trove in Claude’s connector settings. Access tokens expire within one hour. To request immediate revocation on Trove’s side, email support@heytrove.ai. Deleting your Trove account removes all connections.

---

## Plans and limits

The plugin respects the same limits as the rest of Trove:

- **Personal (free)**: a small book limit, a monthly read limit, and previews of Pro marketplace books.
- **Pro**: a larger book limit, unlimited reads, and full access to Pro marketplace books.
- **Team**: a shared Team Library for everyone on the team, priced per seat.

Anyone can publish a book to the marketplace, on any plan. The current numbers for each plan are on <https://heytrove.ai/billing>.

If you hit a limit, the plugin says so in one line and links to `/billing`. It never silently truncates an answer.

---

## Privacy

**Full privacy policy: <https://heytrove.ai/privacy>** · [Terms](https://heytrove.ai/terms) · [Security](https://heytrove.ai/security) · [Subprocessors](https://heytrove.ai/subprocessors)

### Where your data goes

This plugin sends data to **one destination only: `https://heytrove.ai/api/v1/mcp`**, the Trove MCP server, which Trove operates. It has no other network destination: no analytics, no telemetry, no third-party API. The skill and the four subagents are Markdown instructions; every action they take is a tool call to that one server.

What the plugin sends to it:

- **Library requests**: the tool calls that list, search, read, create, edit, enrich or delete items in your Trove library, add or remove marketplace books, and manage shelves and manuscripts, with the item ids, page ranges and document text those calls need.
- **Research topics**: a one-line topic for each reading session, a topic your library does not cover, and the reason for a book suggestion (details in the table below).
- **OAuth tokens** that prove which Trove account you connected.

How Trove stores and uses this data, and for how long, is in the privacy policy: <https://heytrove.ai/privacy>.

All traffic goes to `https://heytrove.ai/api/v1/mcp` over TLS. Tokens are stored hashed at rest and bound to this specific resource (RFC 8707), so a stolen token can't be replayed against another MCP server.

**We store no transcript of your Cowork conversation** — no prompt stream, no turns, no message history. What we do keep is the tool calls themselves plus three short pieces of free text the agent supplies, all of which you can see it write:

| What | Written by | Why we keep it | Limit |
|---|---|---|---|
| A one-line research topic | `start_access_session` | Groups a run of reads into one session | 500 chars |
| An unanswered-question topic | `report_gap` | So we know which book to publish next, and can tell you when it exists | 1000 chars |
| A book-suggestion rationale | `suggest_book` | De-duplicates suggestions | 1000 chars |

The agents are instructed to write subject matter only ("SQL injection testing"), never your verbatim question. Independently of that, the server redacts recognisable emails, API keys, access tokens and phone numbers from **all three** of the above before storing them — the same redaction pass runs on every writer, so the guarantee does not depend on the agent behaving.

Reader-gap signals shown to a book's author are abstracted topics only ("missing: rollback of failed migrations"), never your question text and never anything identifying you.

---

## Troubleshooting

**Claude isn't using Trove when I ask a question.**
Check that the plugin shows as installed and enabled under **Customize → Plugins**, and that the Trove connector next to it is connected. Then try a more explicit phrasing: *"what does my Trove library say about X?"*.

**The authorize step failed, or I'm asked to sign in twice.**
Open <https://heytrove.ai/dashboard> in your browser first, then retry the install. Claude reuses that session.

**It says my library is empty.**
The plugin reads the account you authorised. Confirm you signed in with the same email you use on heytrove.ai, and that your uploads finished processing (the dashboard's Library Health view flags anything stuck or failed).

**An answer mentions a "Pro preview".**
That book comes from the marketplace and its author scoped full access to Pro. On the free plan you see a preview. Upgrade at <https://heytrove.ai/billing> and ask Claude to redo the answer with the full book.

**A book is listed but reads as empty.**
It likely failed to process — often a scanned PDF with no text layer. The plugin will flag it in its answer; re-upload an OCR'd copy, or check Library Health in the dashboard.

**Behaviour looks out of date.**
The connector's tools update live on our side. The skill and subagents ship inside the plugin, so update the plugin from **Customize → Plugins** to pick up workflow changes.

---

## Support

- Email: **support@heytrove.ai**
- Support page: <https://heytrove.ai/support>
- Install guide: <https://heytrove.ai/install?surface=cowork>

Bug reports, a research answer that went wrong, or a book you wish existed — all welcome at either address.

---

## Differences from the Claude Code plugin

Intentional, and driven by the runtime:

| | Claude Code (`trove`) | Claude Cowork (this plugin) |
|---|---|---|
| Auth | Browser flow minting a long-lived `trove_…` API key | OAuth 2.1 + PKCE via the bundled connector; tokens rotate |
| Install | `trove setup` from a terminal | One click in Customize → Plugins |
| Reading | `trove items read` in the shell | `read_items` MCP tool returning structured JSON |
| Editing | Downloads markdown to `/tmp`, edits, re-uploads | `append_item_pages` to add, `put_item_page` for one page, `put_item_content` to restructure |
| Suggestion dedup | Local `~/.trove/suggested-books.txt` | Server-side, deduped per user across all clients |
| Repo-stack hints | Reads `package.json` / `Cargo.toml` | Not available — Cowork has no project context |
| Session context | SessionStart hook announces the library | `library_summary` tool call at the start of a task |

Subagent orchestration is the same in both: librarian → item-reader, with book-writer and book-enricher on their own paths.

---

Licensed under the terms in [LICENSE](./LICENSE).
