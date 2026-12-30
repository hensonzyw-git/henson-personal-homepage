---
key: openalong
lang: en
title: OpenAlong
date: 2026-12-25
updated: 2026-12-30
oneLiner: "Switch AI assistants and pick up where you left off. Follow OpenAlong from the first public source release to the latest update."
tag: Personal platform · Release history
featured: true
repo: https://github.com/hensonzyw-git/OpenAlong
facts: "Hosted version 0.5.6 · Self-hosted source is for noncommercial use and ships separately on GitHub"
did: "I built a platform that lets AI assistants share the preferences, project history and tools I choose to give them."
how: "Assistants connect over MCP. I manage access to projects, memories and services in the console and can disconnect individual assistants."
value: "A new assistant can look up the plan I chose, explain why I picked it and compare it with what was delivered."
cardImage: /ai/openalong/cover.svg
cardImageMode: cover
hasDetail: true
---

## Recent progress

When Grok Build is connected on two Macs, the same app name appears twice on the authorization screen. Which one should I pick? In 0.5.6 I can call one connection “Study Mac” and the other “Travel laptop.” Both names appear with their short IDs the next time I authorize a connection.

I already had OpenAlong on my Mac, but Codex timed out checking for it. The installer was waiting for the cloud plugin catalog just to find out what I had installed locally. Version 0.5.5 checks each plugin marketplace registered on my Mac.

In one of my three tests with 0.5.3, Codex registered the plugin but failed to list its MCP servers. Running setup again left me stuck. With 0.5.4, all three fresh Codex Mac profiles downloaded and installed the plugin from the official site. A second run reused it each time. I still need to test authorization, hook trust and a real tool call on a Mac that has never had OpenAlong installed.

I want to write a preference once and keep using it when I switch assistants. For example, I prefer Markdown for documents, but a project may need a different format. In the 0.5.2 desktop trial, I can review which preferences to share and choose the assistants on each computer that should follow my updates.

On the same Mac, I asked Codex and ChatGPT on the web to look up the same GitHub issue. I then asked each assistant to find a Feishu document and read a specific paragraph. I didn’t have to authorize either service again when I switched assistants. For now, I’m the only person testing these two read-only connections on the hosted service.

I still need to check the first conversation on a second Mac. Even when the file contains the latest rules, I want to see whether the assistant uses them without a reminder.

## Release history

Dates are in UTC. Version 0.1.0 marks the first public release of the self-hosted source. Later dates follow the [official changelog](https://openalong.com/?lang=en#changelog). Linked version numbers open the corresponding GitHub commits.

<table class="release-history">
<thead>
<tr><th scope="col">Version / Date</th><th scope="col">What changed</th></tr>
</thead>
<tbody>
<tr>
<th scope="row">0.5.6<time datetime="2026-12-30">2026-12-30</time></th>
<td>

- **Name any connection.** Under Agent connections in the console, choose Edit name to save or clear a display name. Search by name or short ID. Devices that share a connection also share its name.
- **Rename the current connection in chat.** An assistant signed in with OAuth can show the current name, short ID and proposed name, then save it after I confirm. I manage names for key-based connections in the console. A name neither verifies the device nor changes its permissions.
- **Reuse the Codex Mac desktop sign-in.** The bundled skill now follows the same instructions as the website. Wait for the desktop tools to load, check the same credential store the app uses and start authorization only when the app confirms I’m signed out. This helps prevent an invalid-token error after signing in.
- **Update an existing installation.** I can rename an active connection in the console right away. To use the new skill, I review and confirm the update in the original app, then check the version in a new conversation. Hook trust still needs separate confirmation.

</td>
</tr>
<tr>
<th scope="row">0.5.5<time datetime="2026-12-30">2026-12-30</time></th>
<td>

- **Keep going when the cloud catalog is down.** On Codex Mac, I can install OpenAlong, check its status, repair it and check for updates without waiting for the cloud plugin catalog. I still need a connection to download the package, fetch the signed manifest and sign in to OpenAlong.
- **Check for conflicts on this Mac.** An old entry in my account no longer gets in the way. Setup stops without changing my installation if it finds a plugin or a manually added MCP server with the same name, duplicate tools or hooks, or a local marketplace it cannot read. It leaves disabled and removed plugins alone.
- **Check which version is running.** If setup stops after registering 0.5.3, 0.5.4 or 0.5.5, I can paste the prompt from the website again to finish checking that version. Older installations do not upgrade automatically. After approving an update, I check in a new session that the installed and running versions both say 0.5.5. I still choose which hooks to trust.

</td>
</tr>
<tr>
<th scope="row">0.5.4<time datetime="2026-12-30">2026-12-30</time></th>
<td>

- **Resume with the same prompt.** If the first check in Codex Mac stops after registration, paste the original setup prompt again. The new installer verifies what Codex already installed. There is no need to uninstall the plugin, add an MCP server manually or repeat registration.
- **Allow more time for local checks.** During setup and recovery, Codex can take up to 30 seconds to list MCP servers, up from 5. The total limit stays at 3 minutes. Errors distinguish a timeout, a launch failure, a command error and a configuration conflict. Command failures also show whether Codex registered the plugin.
- **Keep the installed version.** Recovery checks the source, signature, version, files, cache and enabled status of 0.5.3 or 0.5.4. It stops if files are missing, the plugin is disabled or a manually added MCP server has the same name. It preserves my version and update preferences. I still choose which hooks to trust.

</td>
</tr>
<tr>
<th scope="row">0.5.3<time datetime="2026-12-30">2026-12-30</time></th>
<td>

- **Install the Codex Mac plugin.** I paste the prompt from the OpenAlong website into Codex. On a first install, Codex downloads the installer and verifies the signed package. It sets up the MCP connection, a skill and three hooks together. I authorize Codex separately and decide whether to trust the hooks. Codex reuses a working plugin from the same source and leaves disabled plugins alone.
- **Choose permissions.** The six permissions OpenAlong advertises match the six the client requests on first connection. Selecting all six used to fail when obsolete names appeared in the list. I can still decline optional permissions. Existing connections gain no new access automatically.
- **Install on slower networks.** When installing or restoring missing files, Codex Mac, Antigravity and Grok Build now allow up to 30 seconds for each network wait, up from 3 seconds. The overall installation limit rises from 55 seconds to 3 minutes. Session startup, hooks and background update checks keep their existing limits.
- **Upgrade.** Get the latest installer from the OpenAlong website. For now, Codex only notifies me of updates. I decide when to install them. I still review permission and hook changes before updating and confirm trust when the client asks.

</td>
</tr>
<tr>
<th scope="row">0.5.2<time datetime="2026-12-29">2026-12-29</time></th>
<td>

- **Multiline rules.** I can group preferences with headings, lists and blank lines. The limit is 16,384 UTF-8 bytes after normalizing line endings. The preview shows the changes and byte count. If I go over the limit, the original stays intact and I see how many bytes to remove.
- **Follow on this device.** I review the file and the apps that share it before opting in. When I publish a new version, the selected assistants replace just the personal section the next time I use them. Other text stays intact. Local edits to that section stop the update, and I can pause at any time.
- **Connect third-party services.** I can add a third-party remote MCP server in the console and grant or revoke access to each read-only tool individually.
- **Upgrade.** Update the existing plugin on each computer. Earlier permissions and single-line versions carry over. The host may still ask for file access. Older clients need an update to read the new format.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/5a65f246ba634e41cfb0000a21e6999665e82aa6">0.5.1</a><time datetime="2026-12-28">2026-12-28</time></th>
<td>

- **Request access as needed.** Choose permissions when you first connect. A compatible client can request more through the same plugin later. Declining leaves current access in place.
- **Revoke one permission at a time.** Revoking a permission in the console affects every client sharing that connection. Other connections keep their permissions. If you revoke memory access while a project write request is pending, approving the write will not restore memory access.
- **Upgrade.** The hosted service has been updated. Existing connections gain no new access automatically. For self-hosting, back up first and upgrade the service and maintenance jobs together. The independent Hook stays at 1.0.2.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/667ac6a4d88aed9a7a6971f0af77d006ad558fee">0.5.0</a><time datetime="2026-12-26">2026-12-26</time></th>
<td>

**Signed December 26 (UTC) · Personal rules in Codex for Mac**

- **Choose what to share.** One rule I’d like to use is to start every financial analysis with the reporting period and currency. I can keep it on one Mac or share it with compatible devices I authorize for sync on my account, now or later. Only the instance owner can try this feature.
- **Review the changes first.** The preview checks for updates in new sessions. Each Mac needs my approval before changing the global rules file that Codex reads. Choosing Later leaves the file untouched.
- **Conflicts and interruptions.** If both copies have changed, I can compare them before choosing which to keep. If publishing is interrupted, OpenAlong checks the original receipt before trying to write the file or publish again.
- **Updating the hooks.** A change to the startup reminder in the December 26 package required a manual update and a fresh review of the separate Hook 1.0.2 component.
- **Lower peak memory use.** The OpenAlong server now avoids parsing the same data repeatedly during reads and writes. Peak memory use fell in tests under the same load.

**Later updates to the hosted service · Still on 0.5.0**

- **Manage connections.** The console shows connection status, allowed actions and which resources I’ve authorized assistants to use. I can disconnect a service here. Assistants on the same account can reuse existing service permissions while they remain valid.
- **GitHub and Feishu.** Both presets are read-only and limited to my own trial. I can check the title and status of a GitHub issue, search Feishu documents by title and follow a link to read a specific paragraph.
- **One plugin for web and desktop.** The [setup guide](https://openalong.com/install) explains how ChatGPT on the web and Codex for Mac use the same OpenAlong account connection. There’s no extra plugin to install. Local checks in Codex still require my review and approval of the hooks.
- **Approval prompts.** For changes that need approval, I first approve sending the request and then confirm execution. If I can’t do that in the conversation, the prompt tells me to keep the original task ID and return to the approval page.
- **Existing permissions stay in place.** The server allows devices already authorized to receive personal rules to check the version without a separate pairing step. Existing sign-ins gain no new permissions automatically. I still need to verify that changes made on either Mac take effect on the other.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/96abf255424ce25b0f6c0dba03803ac2f568e233">0.3.12</a><time datetime="2026-12-25">2026-12-25</time></th>
<td>

**Codex checks project receipts for each connection**

When you switch to a standalone OpenAlong connection in Codex, the assistant can now use the receipt from OpenAlong to confirm that your latest project update was saved.

- **Switching connections.** Even in the same session and repository, the assistant checks which project the new connection can access and whether it can add records.
- **Separate receipts.** Say the old connection saved a plan, but the new one failed to save the results. The receipt for the plan can’t count as proof that the results were saved. The hook reminds the assistant to check without resubmitting anything.
- **Manual upgrade required.** The hooks now check project activity on the standalone connection, too. Even with automatic updates enabled, you need to install 0.3.12 manually and review the hooks again in Codex. Future compatible updates still follow your existing settings.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/f8ea911e98abd708cc9ed78f44cb0215fc114796">0.3.11</a><time datetime="2026-12-25">2026-12-25</time></th>
<td>

**Keep reviewed Codex hooks across plugin upgrades**

A change to the main plugin could prompt Codex to ask for another review of all three hooks, even when the hooks were unchanged. They now live in a separate local component.

- **Three checks.** At startup, the first hook identifies the project and checks for updates. The second checks receipts after project tool calls. The third reminds the assistant to check for missing Git commits before it stops. They don’t read the chat or submit project records themselves.
- **One connection.** The component uses the existing setup without adding a second account connection or duplicating MCP tools. Compatible plugin upgrades keep unchanged hook files and your update preferences.
- **First migration.** Even with automatic installation enabled, you need to approve the split manually and review the new source in Codex. Changes to scripts, triggers or permissions still need your approval.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/fc97a2795e7a63ceb9819c86f8697c87ea17d509">0.3.10</a><time datetime="2026-12-24">2026-12-24</time></th>
<td>

**One version for the service, plugins and daily rules**

The previous release paired server 0.3.9 with installer 0.3.6 and daily rules 0.3.5. All three could be current, yet it was hard to tell if you’d missed an update. They now share the number 0.3.10.

- Codex and Claude Code check for updates when a session starts. The bundled local connector can also detect a release during ordinary use. An offline device can check again the next time you use it.
- If you enabled automatic installation, compatible clients can update the plugin and fill in missing managed rules from the same generation. A running connector stages the download and installs it after a clean exit.
- Diagnostics distinguish what’s installed, what the current session has loaded and what needs a restart or confirmation. Only the version label changed in the fourth generation of rules. Personal instructions stay intact. Other clients follow their own import or refresh steps.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/a52ee4d2af5f71bb52465e3af4e16727dfe28634">0.3.9</a><time datetime="2026-12-24">2026-12-24</time></th>
<td>

**Find a draft and its supporting files by topic**

“Find my last book club recap and the checklist that went with it” gives the assistant a starting point even if you’ve forgotten the filename.

- **Search.** OpenAlong checks titles, filenames and body text in authorized Daily Projects. It recognizes years, topics and common Chinese terms for reviews and summaries. A title match ranks above a passing mention in another document.
- **Identify the right file.** A delivery can label the main draft, original, annotations, checklist and reference material. A search for an attachment also checks for the main draft. If two titles or branches match, the assistant explains the differences and lets you choose. Upload time alone can’t identify the final copy.
- **Read-only access.** The connection needs search and read permission. You can leave submission, conversation access and automatic recording off. The fourth generation of daily rules adds instructions for finding past work and requires approval to upgrade.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/ab8da3ba602a20b85e0f8795e6a3ced58392ecf4">0.3.8</a><time datetime="2026-12-23">2026-12-23</time></th>
<td>

**Limit the hosted writing trial to the instance owner**

- Only the owner can enable Daily Projects on the hosted service. Invited members and newly appointed administrators keep their regular projects and invitations without gaining access to the trial.
- The console, direct page links and tool calls all check eligibility. The owner still has to opt in and grant permissions to individual OAuth connections. Paid processing requires separate consent.
- This restriction applies to the hosted trial. The self-hosted source now includes the writing features from 0.3.7, and operators can manage access on their own instances.

</td>
</tr>
<tr>
<th scope="row">0.3.7<time datetime="2026-12-23">2026-12-23</time></th>
<td>

**Continue editing the same draft in another assistant**

A project note can explain a decision. Editing a draft also requires the exact text and a specific version to start from. Daily Projects adds a separate space for that work. It starts off disabled.

- **What gets saved.** With permission, an assistant can submit the full visible conversation and editable text when it delivers a chat response, Markdown file or plain text file. Chats without a deliverable stay out. Drafts stay separate from personal memory. The assistant reads back the saved version to check it. Going offline or closing the window early can interrupt the save.
- **Editing and recovery.** The next authorized assistant reads the current draft in full. The service rechecks the version at submission so an older session can’t silently overwrite a newer edit. You choose between branches. Restoring an earlier draft creates a new version.
- **Access.** Search, reading drafts, submitting work and viewing conversations have distinct permissions. Pause submissions or turn the feature off and revoke all Daily Projects grants. The third generation of daily rules needs separate confirmation.
- **Retention.** Conversations expire 30 days after the first save. Adding messages doesn’t reset the clock. The console can collapse and restore original text. It previews affected messages, drafts and tasks before permanent deletion.

The hosted service opened the personal trial only after 0.3.8 added the access restriction.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/1f8e24d0a9f47c3c4f64a0bd718484f3a00fa3c8">0.3.6</a><time datetime="2026-12-22">2026-12-22</time></th>
<td>

**Compare the saved proposal with the final answer**

Imagine the saved plan says “start on an audio cue” and the final answer says “start on a cue.” The project summary alone can easily hide the missing requirement.

- Supported clients can use a receipt’s record ID to retrieve the original proposal, check the record type and look for corrections. Getting a receipt and verifying the text are separate steps.
- If a client can see the outgoing draft before delivery, it can show additions and deletions line by line, keep the full answer and flag changes that haven’t been saved. The server can’t see every client’s final reply or guarantee the assistant used every detail.
- The next assistant reads the record under its own permissions. It separates earlier proposals, confirmed decisions and any new suggestions.
- The website also added a [bilingual changelog](https://github.com/hensonzyw-git/OpenAlong/commit/c3bc357fdff487d40b21162f535e23ab3bf059f7) under this version. Visitors can see the current release and expand older entries without signing in. The 0.3.4 plugin still works without an update.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/2aa8c382dcb6ad1748b4c8a4f31a1c4a3ead2baf">0.3.5</a><time datetime="2026-12-22">2026-12-22</time></th>
<td>

**Fewer network requests when resuming several projects**

Renewing a connection requires a fresh account and permission check. This release combines queries that previously made separate trips over the network.

- In a local test with simulated network latency, database round trips per identity check fell **from five to two**. Actual wait times depend on the network and client. Intermittent failures under concurrent use still needed investigation.
- Every renewal checks current permissions. If the identity service is unavailable, the request fails temporarily instead of treating the account as disabled. Revocation and per-request approval still work as before.
- Only the server changed. The plugin stayed at 0.3.4 and the daily rules at 0.3.2.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/4a24b12a2e7635c6bd831d0faf8576fc07ecc58d">0.3.4</a><time datetime="2026-12-21">2026-12-21</time></th>
<td>

**Preserve quantities, formats and limits in a handoff**

- **Keep the details.** “Deliver three landscape posters and hold publication” specifies a count, orientation, deliverable and restriction. The handoff should keep all four, along with shared constraints, milestones and reasons. The assistant uses the same items in the reply and the project record wherever possible.
- **Attribute decisions.** The receiving assistant distinguishes an earlier proposal, an approved decision and its own interpretation. When authorship is unclear, it attributes the information to the project record.
- **Check before resubmitting.** A write may succeed even if the receipt never arrives. The assistant checks the original project and saved text first. If it can’t confirm the outcome, it leaves it unresolved to avoid a duplicate.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/56fd736474b2cc9bd929f412f5598fc0ccd2b1d3">0.3.3</a><time datetime="2026-12-21">2026-12-21</time></th>
<td>

**Resume a project by name without a repository**

- For writing or research, you can say “continue the exhibition catalogue.” A single matching project is enough to retrieve its history. If several match, the assistant asks first. A folder name alone can’t create or reassign a project.
- The assistant sees recording guidance as it reads the project context. It checks permission to add entries and the automatic recording setting separately from read access.
- The setup guide explains why a plan might be missing even when the project is readable. It distinguishes missing tool parameters, client approval blocks, service denials and uncertain receipts. A stale tool list is the reason to refresh the existing connection.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/2d8e71d45e72bd9974874455a6f27a664709da71">0.3.2</a><time datetime="2026-12-20">2026-12-20</time></th>
<td>

**Keep proposals from conversations without code changes**

- The assistant checks the proposal before delivering it, even if the discussion changed no files and produced no commit. With automatic recording enabled and permission to add entries, it records the version, topic, scope and proposal status.
- When you change or reject a proposal, the assistant preserves the original and adds the change and any known reason. A suggestion stays a suggestion until approved.
- During handoff, the assistant searches earlier entries by topic and keyword, checks corrections and flags gaps. It confirms a save only after receiving a successful receipt and record ID for the right project. If you declined recording, the assistant won’t submit it in a later session.
- Existing users preview and approve the second generation of daily rules. Older connections missing write parameters can still read. Refresh the tools in the original app and verify them in a new session.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/1c2a313fa65644e7709bdb8e4be43ed0f245c98e">0.3.1</a><time datetime="2026-12-19">2026-12-19</time></th>
<td>

**One setup prompt for six clients**

- Codex, Claude Code, Antigravity, Grok Build, Grok Bot and Muse share [one setup prompt](https://openalong.com/install?lang=en). Installation, switching clients, upgrades and adding rules affect only the client where you send it.
- Codex and Claude Code can use local plugins. Other clients use their own rules, private skills or connector instructions. You can reuse an existing connection or connect without adding daily rules.
- Daily rules tell the assistant when to look up preferences and how to match a project. You can preview the changes before letting OpenAlong manage those rules. Plugin-only upgrades preserve personal instructions. Automatic preference saving and project recording have separate switches, both off for new accounts.
- The read-only setup check distinguishes a missing connection, expired login, missing permissions, an empty account and read-only access.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/9c49c17129568b3a9f4f94aafdf3e55f8c11ba8a">0.3.0</a><time datetime="2026-12-18">2026-12-18</time></th>
<td>

**Manage plugin updates and protect stored data**

Version management and plugin updates were originally planned for 0.2.0. They shipped with data protection in 0.3.0. There was no separate 0.2.0 release.

- **Version checks.** A signed release manifest identifies the update source. Diagnostics distinguish the plugin installed on the computer from the version the current session loaded.
- **Upgrade controls.** Codex and Claude Code default to reminders. Each client can opt into automatic installation of compatible updates. New permissions and hook changes still require confirmation. Plugin 0.1.0 needs a one-time manual upgrade from the original instance.
- **Encryption and migration.** OpenAlong encrypts stored memories and project records separately for each account and decrypts them for authorized requests. Older self-hosted installations need to pause writes and verify recovery material before migration.
- **Backup and recovery.** Recovery checks for corrections, deletions and revoked permissions made after the backup. If it can’t establish the latest state, it stops before an old copy can undo those changes.
- **Troubleshooting.** Look up a diagnostic summary by request ID and choose which fields to share. Delegated troubleshooting and privileged maintenance leave an audit trail.

</td>
</tr>
<tr>
<th scope="row"><a href="https://github.com/hensonzyw-git/OpenAlong/commit/23bb3ce374684885f8d07255d803a403077f6da1">0.1.0</a><time datetime="2026-12-17">2026-12-17</time></th>
<td>

**First public release of the self-hosted source**

The first release brought personal memory, project history and external tools together behind a single MCP connection. For example, one assistant can record a book club’s shortlist and another can help pick a book with read-only access to just that project.

- **Personal memory.** Search and correct preferences by topic, import or export them and view earlier versions. During import, you can merge duplicates and review conflicts. “Keep replies brief” and “include every step in tutorials” can coexist as preferences for different situations.
- **Ongoing review.** Choose a collection for weekly checks of unresolved differences using rules alone. Model-assisted review of similar or conflicting preferences requires a separate choice of content and spending limits. Sensitive entries don’t inherit collection permissions.
- **Project history.** Goals, confirmed decisions and recent work appear separately, alongside earlier attempts, the reasons behind choices and next steps. With confirmation, one project can span multiple repositories. Codex and Claude Code plugins can flag Git commits worth checking for missing records.
- **Accounts and connections.** With shared permissions enabled, current and future assistants use the account’s access settings. You can disconnect one without affecting the others. Self-hosted personal mode also supports individual client settings.
- **Tools and tasks.** Add your own MCP services and choose the tools available for queries. Each external service still requires its own authorization. For services that support write requests, the assistant proposes an action, you approve sending it and then confirm execution with the service. The console shows progress and receipts. A read-only book selection example is included.
- **Self-hosting.** Personal mode runs on macOS or Linux without a cloud account or model API key. The repository also covers server deployment, backups, multi-user invitations and OAuth. The source is available for noncommercial use.

</td>
</tr>
</tbody>
</table>

[Why I built OpenAlong](/en/blog/openalong/) · [Back to release history](#release-history)
