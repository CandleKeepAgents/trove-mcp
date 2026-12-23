# Trove for Claude

**One learns. Everyone knows.**

A company's most important knowledge isn't written anywhere. It's created every day, when people work with their agents: a decision, a correction, a better way. Today each of those stays in one session. Ask Claude to keep it, and Trove saves it in a living book that every agent who needs it can read.

## What happens in a session

- **Keep.** When you work something out, say "save this to my deploy book". Claude writes the lesson, shows it to you, and adds it to the book. Trove saves only when you ask: it doesn't record or review your conversation for things to keep.
- **Deliver.** The next time an agent works on that topic, it finds the book, reads the right pages, and answers with page citations you can check, instead of guessing.
- **Keep it living.** Every change is versioned. When a reader's agent finds something a book doesn't cover, the book's author gets the topic (never the question), so the book keeps growing.

## For you

Your sessions build your own library. The lessons you ask Claude to keep go into books you own, so you never explain the same thing twice. Add your PDFs and expert books from the Trove marketplace, and Claude reads and cites them too. Publish a book, and you get the credit when it helps someone else.

Personal is free, and it never needs a team.

## For your team

What one person teaches their agent reaches every teammate's agent. Share a manuscript with your team, and the lesson one person saved becomes part of every teammate's agent the next time it works on that topic. The book stays credited to the person who knew it. Teammates suggest changes, and the owner approves them.

## Why not a second brain or a Git repo?

Most people start with a note vault (a "second brain"), markdown and skills in a Git repo, or scripts they wrote themselves. It works for one person for a while. Then the same problems show up:

| | Note vaults, Git repos and homemade scripts | Trove |
|---|---|---|
| **Getting knowledge in** | Someone has to stop and write it up. Most of what people work out in their sessions never gets written. | Say "save this" in the session where you worked it out, and Claude writes it into the right book. You decide what's kept. |
| **Keeping it current** | Notes go stale, and nobody knows which ones. In a repo, saving a lesson is a commit waiting on a reviewer, and every reader has to pull to see it. | Every change is versioned. Gaps that readers' agents hit go back to the author. Teammates suggest fixes; the owner approves. |
| **Finding the right part** | You build the index yourself. The agent greps by keyword, reads whole files, or loads one or two of the team's hundreds of skills and misses the rest. | The librarian picks the books that cover the question, the reader reads only those pages, and every claim is cited to the page. |
| **Getting it back into the agent** | Sync scripts, hooks, servers and bots that someone has to build and keep running. | One install. A hosted connector; nothing to write, run or maintain. |
| **Sharing** | A vault is one person's. In a repo, only people comfortable with Git and pull requests can add to it. | Share a book with your team in one step. Lawyers, marketers and leads write in plain language, with no Git. |
| **Across agents** | Wired into one tool. | The same books in Claude, ChatGPT, Codex, Cursor and more. |

You don't have to give up what you use. Keep your code and skills in Git and your notes where they are, and put in Trove what your agents need to know.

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
| **item-reader** | Reads the pages on that reading list, opens and closes the access session, and returns findings with citations to specific pages. If a book it read in full does not cover the sub-topic you needed, it tells the book's author as an abstracted topic, never your question, and says so in its findings. |
| **book-writer** | Creates and edits markdown books in your library — new knowledge docs, new chapters, single-page revisions, and updates to your manuscripts. It also undoes edits from version history, deletes books (after you confirm), and manages your shelves and manuscripts. |
| **book-enricher** | Cleans up thin metadata in the background: a book that came in as `scan_001.pdf` with no author and no table of contents gets a real title, author and TOC. |

A typical research turn: the skill orients itself with a library summary → spawns the **librarian** → hands its reading list verbatim to the **item-reader** → folds the findings into an answer that cites each book and page inline. Broad questions get split across several readers running in parallel.

Everything runs through the connector. Cowork has no shell and no filesystem, so there is no CLI to install and nothing written to your machine.

---

## Try it

The skill activates from plain language — no slash command needed. Concrete prompts to start with:

**1. Keep a book from your sessions**

> Start a manuscript called "How we deploy".

Then, whenever you work something out:

> Save what we just figured out to "How we deploy".

Claude shows you the note and adds it after your yes. Share the book with your team, and their agents read it too.

**2. Ask a question against your library**

> What does my library say about testing for SQL injection? Cite the pages.

The librarian picks the two or three books that actually cover it, the reader pulls the relevant pages, and you get an answer that cites each book and page inline, so you can verify every claim.

**3. Find and add a book from the marketplace**

> I need to get up to speed on Prisma. Check the Trove marketplace, add the best book, and summarise how it handles migrations.

The librarian browses community-published listings, subscribes to the best match, then reads it in the same turn. If nothing on the marketplace fits either, it records the gap so we know what to publish next.

**More things that work**

> Is there a book on Kubernetes in the Trove marketplace? Add the best one to my library.

> Add what we just figured out to my "Building for Agents" manuscript.

> My library has a book called scan_001.pdf with no author. Clean up its metadata.

---

## Permissions you grant

When you authorize during install, the connector requests:

- **`library:read`** — list, search and read your items and their tables of contents.
- **`library:write`** — create new markdown items, edit existing ones, restore earlier versions, delete books you own (only after you confirm), manage shelves and manuscripts, share books, manage clubs and requests, and enrich metadata.
- **`marketplace:read`** — browse community-published listings.
- **`marketplace:write`** — subscribe to listings (a subscription counts against your plan's item limit) and remove them again.

Disconnect Trove in Claude’s connector settings. Access tokens expire within one hour. To request immediate revocation on Trove’s side, email support@heytrove.ai. Deleting your Trove account removes all connections.

---

## What the connector's tools can do

The connector gives Claude every tool on the Trove server. Most only read your library or add to your own books. These do more:

| Kind of action | What the tools can do | Tools |
|---|---|---|
| **Delete or overwrite** | Permanently delete books you own. Delete shelves and clubs. Replace or remove text in a book, or go back to an earlier version. Rebuild a book from its original file. Archive a manuscript. | `delete_items`, `delete_shelf`, `delete_club`, `put_item_content`, `put_item_page`, `edit_book`, `restore_item_version`, `reprocess_item`, `archive_manuscript`, `update_manuscript` |
| **Send to other people** | Email people an invitation to a club. Send a proposed change to the owner of a team book. Approve or decline a teammate's change. Tell readers that the topic they were missing is now in your book. Send a missing topic to a book's author. | `invite_to_club`, `suggest_change`, `withdraw_suggestion`, `decide_suggestion`, `resolve_book_gap`, `report_gap` |
| **Send to Trove** | Log a one-line research topic, a topic your library doesn't cover, a book suggestion, a book that reads badly, or whether you accepted an offer to share. | `start_access_session`, `report_gap`, `suggest_book`, `flag_item`, `record_club_share_offer` |
| **Read your past chats (onboarding only)** | If you ask for the Trove onboarding, Claude reads your past chats, memory, projects and files to suggest your first books, and sends Trove a report. See [Privacy](#privacy). | `onboarding` |
| **Share, or change who has access** | Move a book to your team. Create a manuscript for a team. Put a book on a team shelf. Share a book with a club, or stop sharing it. Create or reset a club's invite link. Join or leave a club, or remove a member. | `share_with_team`, `create_manuscript`, `add_to_shelf`, `remove_from_shelf`, `share_to_club`, `unshare_from_club`, `create_club`, `club_invite_link`, `join_club`, `leave_club`, `remove_club_member` |
| **Add or remove marketplace books** | Add a listed book to your library, or take it out. Adding is free and uses one library slot. | `subscribe_marketplace`, `unsubscribe_marketplace` |

No tool takes a payment, changes your plan, or publishes a book to the marketplace. Claude asks you before it deletes a book, emails anyone, or shares a book.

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

**We store no transcript of your Cowork conversation** — no prompt stream, no turns, no message history. Nothing in the plugin reviews your session for things to save. A book changes only when you ask.

**The one exception is the onboarding, which runs only if you ask for it.** Claude then reads your past chats, memory, custom instructions, projects, files and Trove books, and sends Trove a report: your name, role, company and team, counts, up to six short quotes of instructions you repeated, first names of people who come up often, and the books it suggests. A filter removes recognisable emails, phone numbers, keys and passwords first. Only you can open the report unless you share it. The privacy policy lists everything it holds.

What we do keep is the tool calls themselves plus three short pieces of free text the agent supplies, all of which you can see it write:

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
