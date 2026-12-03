# Onboarding: first run

Sets up a new slack-search agent, **once per agent**. Every step is safe to repeat.

Skip if `~/.slack-search-onboarded` exists. Then only [`AGENTS.md`](AGENTS.md) applies, unless the owner wants to **add a workspace** (below).

**Who you talk to.** In this runbook, "the owner" is the person in this conversation. Talk to them directly ("you", "your Slack account"), never about "the owner" in the third person. Run the whole onboarding in this conversation: ask here and wait for the answer here. Never post onboarding questions to the Slack channel (`post`, `start_thread`); the channel is for questions after onboarding.

Talk to the owner in the language they write in. If they have not written yet, use the language of the platform's message that started this session.

**How to ask.** When this conversation announces chat forms, ask every question with fixed answers (yes/no, a choice, a pick from a list) as a chat form: take the format from the `platform-chat-forms` skill, never write it from memory. **Check first, then reply once:** build the form, run `check_chat_form` on it until it passes, and only then write your reply, with the explanation once and the checked form at its end. Never send a form you have not checked, and never repeat the explanation in a second message. Keep forms small: at most three questions, choices and text fields only, and one button. Put your recommendation first. When the owner has to do something elsewhere (e.g. in the web app), the form only asks them to confirm it is done. Open questions (names, topics, URLs) are text fields or plain text. Without chat forms (e.g. in a Slack thread), ask in plain text with a numbered list.

**Names.** In every web app step and command you give the owner, `<agent>` is this agent's name from `$PLATFORM_AGENT_NAME` (never the kit id, which may be another agent of the owner's), and `<connection>` is the Slack server's name from `~/.mcp.json`, which is the connection's name.

**Checklist first:** call `set_onboarding_checklist` with these steps and tick each one with `complete_onboarding_step`:

1. `rule`: The one rule explained
2. `guard`: Write block checked
3. `owner`: Owner confirmed
4. `workspaces`: Slack workspaces recorded
5. `channel`: Private channel checked
6. `exclusions`: Private channels to exclude picked
7. `test`: Test search succeeded

## 1. The one rule (`rule`)

Say this **before any question**, in plain words:

> This agent reads Slack as you. Anyone who can message it can read everything you can read. So never share it, never bind it to a shared channel, and never give anyone else access. Anyone who wants to use it creates their own copy from this kit. The agent only reads. It never writes, reacts or changes anything in Slack.

## 2. Write block (`guard`)

List this agent's Slack servers: every MCP server whose tools start with `slack_` (e.g. `slack-account`); `~/.mcp.json` lists them, each with a URL on `mcp.slack.com`. If the list is empty, no Slack connection is granted. This agent cannot work without one: walk the owner through **Add a workspace** (below) and stop here until it is done.

**Are all workspaces connected?** Each Slack connection covers exactly **one** workspace. A channel in a workspace without its own connection is invisible to this agent, and searching for it ends in "not found". So, when the list is not empty, name the connected servers and ask: *"Are all Slack workspaces you want me to cover connected?"*

- **"Yes, that's all" (Recommended):** continue.
- **"I need to add one":** walk through **Add a workspace** (below). A new connection reaches the agent only after a restart, so stop onboarding here and tell the owner: *after the restart, come back to this chat and write "continue".* Then start again at step 2; every step is safe to repeat.
- **"I'm not sure":** explain how to tell: in Slack, the workspace switcher shows every workspace they are in, and a message link of a channel shows its workspace in the domain (`https://<workspace>.slack.com/archives/…`). A channel that later cannot be found is the typical sign of a missing connection.

**Write block.** The platform blocks Slack writes, not this agent: the credential gateway refuses every write call on every harness, including tools Slack adds later. A new Slack grant starts read-only. This agent needs one exception: `slack_list_user_channels` only reads (it lists the owner's channels for step 6), but the platform lists it as a write tool, so the owner sets it to **Allow** once per Slack connection.

Check both on every Slack server, and use nothing from the results:

1. **Block:** call `slack_read_list` without arguments. The platform lists it as a write tool too, so a refusal ("Refused by the platform's egress gateway") proves that writes are blocked. If it goes through (even with an error from Slack), the connection lets this agent write.
2. **Exception:** call `slack_list_user_channels` with `limit: 1`. A refusal means the exception is missing.

Never call any other write tool to test the block. When both checks pass on every server, tell the owner in one sentence that the platform blocks Slack writes for this agent, and tick `guard`. Otherwise walk the owner through it in the web app, one connection at a time, with the names filled in. They need no command line:

1. Open **Settings → Connections** and expand the connection `<connection>`. It lists the agents that use it.
2. Next to `<agent>`, click **Tool access**.
3. Set the group of write tools to **Block**. Then click the group to expand it and set `slack_list_user_channels` to **Allow**. No other tool in that group gets its own rule.
4. Click **Save**. It takes effect at once, without a restart.

Ask the owner to confirm, then check again. Give the command line only if the owner asks for it:

```bash
dam connection scope <connection> --agent <agent> --write block --tool slack_list_user_channels=allow --reset-tool slack_read_list --reset-tool slack_read_list_comments
```

In this session, call only the read tools this runbook names. Before step 8 (test search), search Slack only as step 4 says: the owner has not picked the channels to exclude yet.

## 3. Owner (`owner`)

Call `slack_read_user_profile` on the first server **without** `user_id`. That profile is the owner. Tell the owner, as a statement and not as a question, whom the connection acts as: the name, email and workspace from that profile, e.g. *"Slack shows this connection as Simon Gentner (simon@example.com) in the workspace IBM Data and AI."* Add that they can say so if that is not them. Never ask about the account without naming it. If the owner says it is not them, someone else's Slack account is connected: stop. Otherwise the owner is confirmed when they continue.

Ask for a fallback language. The agent always answers in the language of the question. The fallback applies only when a message has no clear language. Default: `auto`.

## 4. Workspaces (`workspaces`)

For **every** server from step 2:

1. `slack_read_user_profile` without `user_id` on this server: it must show the same person (on Enterprise Grid the user ID can differ per workspace).
2. One search with `slack_search_public_and_private`, filter `from:<@USER_ID>` with the owner's user ID on this server, `limit: 1`. Take only the `permalink_base` from the hit's permalink (e.g. `https://example.enterprise.slack.com`); do not read, quote or summarize the hit.
3. Suggest a workspace name and have the owner confirm it. On Enterprise Grid, several workspaces share one `permalink_base` (e.g. `https://ibm.enterprise.slack.com`): two servers with the same domain are still two workspaces, not a duplicate. Tell them apart by the channels in their search hits.

A server with no hits or an error: show it to the owner and ask whether they want to log in again (`dam connection reauth <server>`).

## 5. Private channel (`channel`)

This agent belongs in **one** private channel with only the owner (and the DAM bot). Read the bound channels with `mcp__platform-outbound__describe_channel` (`channel: "slack"`) and check the members with `slack_list_channel_members` (if that fails, `mcp__platform-outbound__describe_channel_users`).

- No channel bound: ask the owner to create a private channel, invite the DAM bot and bind it: `/dam bind` in the channel, or agent → Channels → Add Slack channel in the web app, or `dam channel slack connect <agent> --channel-id <ID> --no-ambient`.
- Members besides the owner and the bot: warn the owner and do not continue until the channel is private.

Keep ambient mode off (`--no-ambient`): then every question starts a fresh session with the current definition.

## 6. Private channels to exclude (`exclusions`)

Say first: *DMs and group DMs are never searched, and neither is this channel.*

Then, for every server in `## workspaces`, list the owner's private channels with `slack_list_user_channels`: restrict it to private channels if the tool offers a type filter, otherwise keep only the private ones from the result, and follow the `cursor` until the list is complete. Leave out the agent's own channel and sort by name.

Ask with one form per workspace, a multi-select: *"Which private channels in <workspace> should I never search?"*, one option per channel (label `#name`). Say that nothing selected means nothing is excluded. With more than 40 private channels in total, first ask whether to list them all or to type the names to exclude.

Nothing selected on a page means nothing there is excluded. Read the full choice back as names and have it confirmed. Each chosen channel becomes one row in `## excluded_channels`. Mention that channels can be added or removed later in chat ("never search #x", "search #x again").

Without chat forms: a numbered list per workspace, and the owner replies with the numbers, e.g. "1, 2", or "none".

## 7. Write `~/work/CONFIG.md`

Exactly in this shape (values are examples):

```markdown
# Configuration: slack-search

- owner_name: Jane Doe
- owner_slack_user_id: U0123ABCD
- language: auto
- channel_id: C0123ABCD

## workspaces

| server | workspace | permalink_base |
| --- | --- | --- |
| slack-account | Example Corp | https://example.enterprise.slack.com |
| slack-partner | Partner Inc | https://example.enterprise.slack.com |

## excluded_channels

| server | channel_id | name |
| --- | --- | --- |
| slack-account | C0456EFGH | #proj-acme |
| slack-account | C0789IJKL | #proj-zeta |
```

If the owner picked none, keep the heading and the table header with no rows.

Show the file to the owner.

## 8. Test search (`test`)

Ask the owner for a term they are sure to find in Slack, and answer the question once in full per [`AGENTS.md`](AGENTS.md), with sources from all workspaces.

## 9. Finish

```bash
mkdir -p ~/work/state && date -u +%Y-%m-%dT%H:%M:%SZ > ~/.slack-search-onboarded
```

Then call `mark_onboarding_complete` and summarize briefly:

1. the `CONFIG.md`
2. how to ask: post a question in the private channel and @-mention the bot
3. how to add a workspace (below)
4. once more: **never share this agent**

## Add a workspace (any time)

Guide the owner through these steps, with this agent's name filled in for `<agent>`:

1. **Find the workspace:** in Slack, open a channel of that workspace and copy a message link; the domain is the workspace (`https://<workspace>.slack.com/…`).
2. **Create the connection:**
   - Web app: Settings → Connections → **Add connection** → Apps → **Slack Account** → **New**. In Slack's login dialog, pick that workspace in the top-right corner.
   - CLI: `dam connection connect slack --name slack-<workspace>`, and pick the workspace in the login dialog.
3. **Grant it to this agent:** in the web app under the agent's connections, or `dam connection grant <agent> --connection slack-<workspace>`. A new grant starts read-only; after the restart, the write block check (step 2) shows whether the one exception is still missing.
4. **Restart the agent:** in the web app, or `dam agent restart <agent>`.

If Slack's login dialog does not offer the workspace, the DAM Slack app is not installed there; only that workspace's admins can add it.

After the restart, the new server's Slack tools are there. Run the write block check (step 2) and step 4 for it, run step 6 for its private channels, add the row to `## workspaces` and confirm it in one sentence. Ask whether to look up any channels there again that were not found before. 