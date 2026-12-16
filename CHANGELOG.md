# What changed, version by version

Every build that leaves this machine carries a number of its own, and every
number is here. Newest first.

The program looks for a new version once a day and says so in one strip; there
is also **Check for updates** in its own menu. Updating is the same line that
installs it: `curl -fsSL https://vobuda.com/install.sh | sh`.

---

## 4.4.0 — 16 December 2026

**The director can no longer merge protected files on its own.** Changes to git hooks, agent settings or MCP setup merge only after you type the approval yourself (with Touch ID on a Mac that has it); `AGENTS.md` alone takes a typed yes, which now survives a restart and a failed attempt. The window also no longer marks broad folders, such as your common projects folder, as trusted for Codex or Claude.

**Set limits separately for Claude and Codex.** When both agents are set up and ready to use, both limits menus show separate sections for Claude and Codex. You can choose a different value in each section. If only one agent is ready, only its section appears.

**Keep typing after dropping a picture.** The director keeps keyboard focus when you drop a picture into its terminal.

**Find and continue past conversations.** The Past conversations menu has two tabs, **Directors** and **All folders**, and remembers which one you last used. In **Directors**, conversations are grouped by project. Select one to see a short summary, then choose **Continue conversation** to pick up where you left off.

**See the effort the director started with.** The model menu shows the starting effort level and marks it as the default when the director inherited that setting.

**Hiring keeps the director’s column the same width.** New members join the team column without squeezing the director’s terminal.

**Members’ reports reach the director even when they run a helper.** Members who have finished their work can be let go.

**Mac builds now require Apple silicon.** Intel Macs stay on 4.3.9. If you see an offer to update to 4.4.0, the installer stops before downloading and explains that 4.3.9 is the last version for your Mac.

**BMad Method was updated to 7.2.1.**

**A member’s copy has the project’s skills.** When a member is hired, its copy of the project gets the skills, commands and agent instructions that git does not carry, BMad included. They go when the copy goes.

**Escape closes the top popup, and only that.** The share, model, Past conversations and every other menu close on Escape the way the limits menu does, the newest first, and the press never reaches the agent's block, which could have taken it as an interrupt.

**The first click after a restart selects the tab.** A click that only brought the window forward is now completed on the tab you pressed.

**Times beside the lines stay with their lines, or are not shown.** After the window is resized, a line keeps the minute it was written in, or shows none when the window cannot be sure of it. Rules, borders, an agent’s input box and its footer never show a minute, and a conversation an agent draws again after a restart shows none.

**The command line says when it cannot.** `vobuda do` with a name the window does not know, or an action that cannot be done, prints why and exits with an error instead of staying silent. `vobuda do app.quit` now quits the program as the menu's Quit does.

**A press says what it really changed.** `vobuda press` waits for the screen to finish drawing before it answers, and names a tab that switched even when the strip has not drawn it yet.

**Editing the agent list no longer drops a team.** A director or member whose agent keeps running stays on the team, whatever you change in `agents.json`, until that agent ends.

**Summaries use your own agent account.** When a director stops working, vobuda asks the same agent, Claude Code or Codex, for the summary, using an inexpensive model from that agent’s own list and staying within a daily limit. Opening the menu spends nothing. If a conversation’s folder is gone, **Continue conversation** says which folder instead of starting somewhere else. They are asked only on your own Claude or ChatGPT subscription, and you can turn them off in Settings → Agents.

**A restart brings your team back as it was.** Directors resume their own conversations and keep their project, members you dismissed stay dismissed, and the keyboard goes to the director. A reply to the restart message no longer takes you to another tab. The offer to bring back a team after you quit stays until you answer it.

**A tab’s close button that has just moved ignores the click.** Tabs widen on their own after a start, so a click aimed at one tab no longer closes the one that slid under the pointer.

**Merging a member’s work is smoother.** You can merge it as soon as the member reports. If the only protected file it changes is the project’s `AGENTS.md`, you approve it by typing `yes` in the director’s terminal and pressing Enter.

**Codex starts and stops cleanly.** vobuda marks the folder as trusted for Codex before a director or a member starts there, so it no longer waits at that question; a folder you marked untrusted stays so. Closing a Codex terminal no longer leaves Codex running in the background.

**Menus and notices tidy up after themselves.** Closing the limit, share or progress menu puts the keyboard back in the director. Notices about a finished dismissal or merge leave on their own, and **New** clears the old progress and tab title while keeping your limit and share.

**The first member opens beside the director** even if the director asked to fold it, and the director’s terminal widens again when members leave.

**Limits follow your Claude profile.** If you use `CLAUDE_CONFIG_DIR`, sign-in, usage and cost are read from that profile.

## 4.3.9 — 12 December 2026

**Keep your place while reading.** Scroll up and the page stays on the line you’re reading while new text arrives. Scroll to the bottom to follow new text again. The automatic pause for questions and replies introduced in 4.3.8 has been removed.

**The director’s page stays put while you type.** It also keeps your reading position as members join, fold away, hand over, or leave.

**Change a member’s model or effort from its card.** The change takes effect right away, even mid-turn.

**A director’s weekly share counts what the director and its team have used since you assigned it.**

**A new director opens quietly.** It says “Ready to work. What are we doing?” and you can start typing right away.

**Duet and Dots are now one plugin, Chat Tasks.** Each keeps its own button and has its own switch. Turn off either one to hide its button and pause its tasks. Your connection is kept for when you turn it back on.

**Every plugin explains how to get started.** See what you’ll need before installing, then use First steps for what to do next.

**Codex updates the copy your shell uses.** If you have more than one copy, the update notice shows which one will be updated.

**Fewer false stuck alerts and fresher Progress counts.** The director gets the current count of registered work, and long tasks that are still making progress are less likely to trigger an alert.

**Settings and agent status save reliably when several updates arrive together.** Pairing also stops waiting if the other Mac sends only part of its reply.

## 4.3.8 — 11 December 2026

**A scrolled-up window stays where you put it while an agent writes, even when the agent redraws its whole screen.**

**A question or answer an agent addresses to you stays in front of you until you answer or scroll on; after your answer the view moves to the next one, or to the bottom.**

**Change a working member's model and effort from its card; the lists come from Claude Code's and Codex's own catalogs.**

**Give each director its own share of the week, beside the week's limit.**

**New plugin Claude Duet: a task sent from Claude Duet opens a new director here and its answer goes back.**

**New plugin Codex Dots: the same for OpenAI's dots in ChatGPT, with the plans it works on shown when you switch it on.**

**Notes: a reminder can open a new director with the note as its task; the note's mark shows that director.**

**Plugins can open a director and show it; only the program's own processes for a plugin may do so.**

**The week's limit is no longer announced as reset when two readings disagree.**

**A member that is still writing is no longer called stuck.**

**Notes made on a desk while the workshop is unreachable survive a quit; an unreadable offline-edits file is kept, not overwritten.**

**Restoring settings is no longer undone by a save that finishes at the same moment.**

**Sketch pins no longer use the processor while nothing moves.**

**Project checks are steadier.**

**Translations updated.**

## 4.3.7 — 7 December 2026

**Monitor your workshop Mac from the paired Mac.**

**Notes sync between paired Macs and keep edits made offline.**

**Your Dock buttons stay the same on both Macs.**

**Remote work opens without freezing or showing a blank panel.**

**Codex members on the other Mac start with access to their own copy of the project.**

**Codex members’ replies reach the director, and their cards show when Codex is available.**

**Use this Mac’s power to start new members here, then switch back to the workshop whenever you want.**

**The director only gets alerts that need action, Progress counts merged work, and routine notices go to the log.**

**Folded Claude members get an immediate refusal when a tool needs permission.**

**vobuda warns you three days before your Claude sign-in expires.**

**In Settings, choose how the director reports, how much detail it gives, and how it hires.**

**See and edit the context the window gives the director and members, with its token cost. You can turn off the rules block in Settings.**

**Leave comments directly on a sketch.**

**Roles can learn from work. Accept or reject proposed changes, or restore an earlier version.**

**The director’s role has clearer instructions.**

**The Map leaves out members’ project copies.**

**Fault reports remove passwords, downloads use HTTPS, and buttons from the other Mac cannot run commands.**

**The Linux arm64 and amd64 packages can build side by side.**

**Project checks run more reliably.**

**Translations are up to date.**

## 4.3.6 — 3 December 2026

**Checks after a merge no longer load the whole Mac.** Merged pieces waiting on the same version are checked by one run, one run at a time, and all checks together stay within half the machine. A change to a project's notes alone starts no checks.

**The director's block takes the keyboard by itself.** When the director's tab is shown — the window comes to the front, you switch to the tab, a director starts or a panel closes — what you type goes straight to the director, without a click. A field you are typing in keeps the keyboard.

**The director's cap chip stands out.** It is amber with a small gauge and turns red when a limit stops hiring; its tooltip says which limit.

**The Monitor colours each core by its kind.** Each core bar takes the colour of its kind, as the Mac itself names them, with a short legend of each kind's load under the bars.

**Usage counts no longer ask at first start.** They are on, with the switch in Settings → Data and privacy; a settings file that cannot be read sends nothing.

**A release builds for the Mac and both Linux systems at the same time** when the machine is otherwise free, and stops with a plain message if one build dies.

**The "awake" switch lets the Mac sleep on time** even when its moment passes while it is settling.

## 4.3.5 — 30 November 2026

**One "Update all" button for vobuda and its plugins.** Instead of a separate update for each plugin, one bar says what is out. "Update all" updates vobuda first and, after the restart, the plugins by themselves; when only plugins have updates, it updates them right away. If something fails, the bar says what and why, the rest still updates, and "Try again" repeats only what failed. Claude Code and Codex keep their own buttons. This starts with the first update after 4.3.5.

**Before restarting by itself after an update, vobuda checks every window.** If it finds work running in any of them, or work for another Mac, or cannot check, it does not restart by itself and says why.

**The Design and Swarm plugins are gone.** They can no longer be installed or opened. If you have either, vobuda deletes it when it starts, together with the work kept in its folder. "Open as a page" in Files is now only for Markdown files.

**Pages are kept apart from the program.** A site in a page block can no longer open vobuda's own pages.

**Each director has its own usage cap.** "Cap N%" is now a drop-down in the director's header beside the project, no longer in the bottom strip. A pick changes only that director's cap and only that director is told. A Codex director's cap counts Codex's own limit.

**The Monitor shows the processor and the video chip.** On top, the processor's name, cores and how busy it is, with a bar for each core; below, one bar for the video chip with its name, cores and how busy it is.

**The Notes can remove every done note at once.** "Delete all done" asks once and leaves the rest. A note marked "sent" can be unmarked, and a command by number now refuses when the list has changed since you last read it. Update Notes in Plugins.

**Agents no longer wait for a window that is closed.** With no vobuda window open, an agent's window commands answer in a few seconds that no window is open instead of hanging, and an agent outside vobuda is not told about a window it does not have.

**The window works the processor less with many busy blocks.** Its files are written beside the work instead of in its way, the same state is not sent twice, and tabs you cannot see stop drawing until you open them again.

## 4.3.3 — 28 November 2026

**The road away from home is Tailscale.** Tor and the pairing number are gone. Install Tailscale on both Macs, sign in with one account, and a pair made at home also works when you are away; the panel says which way the link goes: at home by cable or over the network, or through Tailscale. Install 4.3.3 on both Macs and update Remote work in Plugins. A pair you made by a number in 4.3.2 may need to be made again.

**Your other Macs pair by themselves through your own Tailscale.** A Mac signed in to the same Tailscale account can connect to the workshop (the Mac that does the work) with nothing pressed there. This is on from the start; "Let my Macs in from Tailscale without confirming" on the workshop turns it off. Another person's, shared and tagged devices are not let in, and the workshop lists every Mac that joined this way.

**A temporary sign-in on someone else's Mac.** Connect through Tailscale as "Someone else's — temporary sign-in" for 1 to 12 hours. The link also ends when the vobuda window is closed or there is no link for 15 minutes. "Finish and erase everything" removes the link key, vobuda's settings, caches, logs and the app itself, and says what you still have to do, such as signing out of Tailscale.

**The director and Codex members work on the workshop.** With Remote work on, calling a director starts it on the workshop, with the projects, memory and sign-ins that are there, and the people it hires work there too. A Codex member now goes to the workshop like a Claude one. "The director may work here" on the workshop turns this off for a Mac. If the workshop does not answer, nothing starts on your Mac until you press "Work here for now". Update the Director in Plugins; it needs this version.

**The work stays on the Mac that does it.** While your director runs on the workshop, the team's sessions and saved terminal text, its history, log and rules, and your Notes are kept there. The Mac you write at keeps the pairing and your own settings. A temporary sign-in does not get the workshop's Notes.

**A hire onto the other Mac shows that it is waiting.** The member's block appears at once and says which step it is on. If the link drops, the hire waits, says when it will try again and finishes by itself; closing the block cancels it.

**Remote work stays on its own Mac.** Its pairs and settings no longer travel through the iCloud settings sync or into the dated archives, and a pair that came from another Mac is set aside instead of being listed. A workshop that lost its role takes it back by itself, and its service comes back without a restart. The workshop can hire people for its own work while it is paired.

**Disconnecting removes everything of the link.** Keys, folders, settings and the members' copies go on both Macs, after their work is brought back. The panel says what was removed and what it kept so that no work is lost. If the other Mac does not answer, press "Disconnect" there too.

**The Notes can stop blinking for a while.** Choose 1, 12 or 24 hours in the Notes panel; the button says until when, and "Blink again" ends it early. Update Notes in Plugins.

**A director offers to go on with open work.** Before its first reply it looks at the status notes of your projects and says in one line what is left or waiting for you; answer "yes" to carry on. Update the Director in Plugins.

**Clearer messages when something on the other Mac is wrong.** The Remote work panel now says whether Claude is missing, not found, signed out or cannot read its sign-in, and what to do; it says so too when it cannot read its own state. A hire refused for a missing git name or email names the Mac and the command.

**Fixed: work and teams between two Macs.** Work brought back from members on the other Mac counts in Progress. A projects folder path copied from another Mac is read under your own home folder. Rules copied from another Mac now say what to do. `team read` answers while members are starting, and a hire onto the other Mac says "hired" only when the task has reached the member.

## 4.3.2 — 25 November 2026

**Typing over a selection in an agent's input replaces it, as in a text editor.** Select a word with a double click or a drag, then type a letter or start a word: the selection goes and your text takes its place. Cmd+V with text or a picture replaces the selection the same way, and a Cmd+C between selecting and typing no longer spoils it. This works in Claude Code's full-screen mode too.

**The director starts on the agent you have.** On its first start vobuda looks at which agents are on this computer. With only Codex, the director runs on Codex without asking; with only Claude, on Claude; with both, both are ticked and the small card asks which one you want. Ticks you set yourself are kept.

**Remote work across the internet.** Another Mac, even one in another country, can do the work: Remote work on that Mac shows a number, you type it into vobuda on yours, and the two find each other through Tor, which is built into the program. It is free and needs no server of ours. When the two Macs can reach each other directly, the work goes directly; otherwise it stays on Tor. For safety, no number is given while the Mac that does the work still lets people in with a password; vobuda then shows the one Terminal line that turns that off. Mac only. Update Remote work in Plugins; it needs this version.

**The Map shows who works where.** While a team works, the Map lists its members in a corner, puts a badge on each part whose files a member is working on, and names the member in that part's card. Update the Map in Plugins.

**The director picks each member's model by the work.** When you leave the model to Claude, the director gives a cheaper model to lookups and simple work and a stronger one to hard work and every review. A model you name still wins, and the member's card says who chose its model. Update the Director in Plugins; it needs this version.

**The window works the processor less while agents run.** The agent bar's clock no longer redraws the whole bar every second, and a member's mark is redrawn only when it changes.

**Terminals start when the settings folder has a long path.** With vobuda's settings folder under a long path (folder names in Cyrillic, for example), every terminal could fail with "the keeper did not answer". Terminals now start wherever the folder is.

## 4.3.1 — 21 November 2026

**Members start again exactly as in 4.2.8.** 4.3.0 started members so strictly that on most machines it refused to start them at all: a plugin or hook of your own in Claude, a Claude Code update, a setting of your own in Codex, or a project's own `.claude` settings was enough. A member now starts the way it did in 4.2.8, and a hire says "hired" as soon as its block is on the screen.

**No "Start Codex with restrictions" card.** A Codex member starts without asking you anything, as before.

**The Rules tab says what it does for now.** Rules are recorded and told to every member in words, but they are not enforced on members yet; a line above them says so.

**A member hired to read reads and writes again, as in 4.2.8.** The read-only start that 4.3.0 gave it is gone.

**You choose which agent the director runs on.** In Settings → Agents, "Director on Claude" and "Director on Codex": with one ticked the director starts on it at once, and with both ticked a small card in the middle of the window asks which one you want.

**A right click on a member's header opens its card:** its agent, model, effort, advisor, context, task, time and last step. The header also shows how full its context is, as a percentage.

**Claude picks a member's model.** "Default model for Claude members" now opens on "Claude decides", so a member you did not give a model starts on the one Claude Code itself would use. A model you choose yourself still wins.

**The commands menu speaks your language again.** It shows the names in your language, such as "compact the conversation", with the command under each name.

**Linux packages for ordinary x86_64 computers are back.**

## 4.3.0 — 20 November 2026

**The window keeps the team's rules, and you approve every change.** A new Rules tab shows what the team may do: folders, network, models, pushes. A member starts inside those limits, in its own copy, and cannot change them; a director or a member may only ask, and a change takes effect after you confirm it with Touch ID or your password.

**Readers stay readers.** A member hired to look something up or to review starts read-only in a Git project: it reads and runs `git status`, and writes only in a scratch folder of its own. A hire that could not start now says so, and why, instead of "hired".

**The skills and commands menus show a skill's full description.** A press on the description opens it in full; a press on the name types the command without sending it. Beside a folder of skills you can add your own shortcut, a chip that types it; removing one asks first.

**A right click on a member's strip shows who it is:** its agent, model, effort, advisor, how full its context is and the piece it works on.

**The board tells the truth about finished work.** A piece really merged shows done ✓; a merge that was refused shows in red, with the reason.

**No false alarms about stuck members.** A member that keeps printing is no longer reported as stuck; one that is silent still is.

**Reports go to their own director.** With two windows whose members share a name, each report reaches the director that hired its member.

**Notices go only to directors that are working.** A closed or idle director is no longer woken by them.

**Members on Codex.** Codex no longer calls its own notification in a loop, a member starts on a model your ChatGPT account can use, and its conversation leaves Codex's Recent list when it is dismissed.

**Claude members start on the model you set.** "Default model for Claude members" in the Director panel, Sonnet unless you choose.

**The team cleans up after itself.** A dismissed member's copy and branch are removed, with a recovery branch kept for 14 days. Update the Director in Plugins; it needs this version.

## 4.2.8 — 16 November 2026

**A panel you close can no longer stay drawn over the window.** If you shut the Notes panel (or any module's panel) just as the program was still drawing it, the panel could appear a moment later with no way to close it: its ×, Esc and the button on the top strip did nothing, and only a restart took it away. The program now closes a panel that is drawn after you closed it, remembers a close that came too early, and every few seconds closes any panel nothing holds. Every close is written in the log.

**Notes has an alarm.** Give a note a date and time (a picker in the unfolded note, or `vobuda notes add "…" --due "2026-11-16 09:00"`) and when the time comes the Notes panel opens by itself, the note blinks and so does the button on the top strip. A press puts the blinking to sleep for 10 minutes; it blinks again after, until you hand the note to an agent or mark it done. Update Notes in Plugins; it needs this version.

**Swarm and Design are no longer offered.** Hardly anyone used them, so they leave the Plugins list. If you have either installed, nothing is taken from you: Design keeps working in this version and goes in the next one, and the Swarm keeps working as the copy you installed, but it gets no more updates and is not offered to anyone new. You can remove either one in Plugins whenever you like.

**A member can work on Codex.** When Codex is on this machine, signed in and has limit left, the director can hire a member on it. The director's card shows a line for each agent with its own cap, a Codex member's header names its model and effort, and a switch in Settings sends pictures, icons and SVG to Codex. Update the Director in Plugins; it needs this version.

**The week figure is one figure, and a limit reset reaches every agent.** The card, `team progress`, the cap and the Watchdog read the same, newest reading of the week. When the limit drops (96 % to 20 %, say), every director and every member is told once.

**A stuck member is noticed.** A piece that is late, or a member silent for ten minutes, is told to its director at once and again every five minutes until it acts, and to you after thirty minutes.

**Progress shows the time left.** From the first minute each open piece shows the time spent beside the time expected, its own time left, its member's last step and a mark when it is late.

**The ☕ chip keeps the display on, and writes less.** The hold takes the screen the way you last chose it and remembers it across a restart. The file that holds it was rewritten every second while a hold had no end; it is now written only when something changes.

**Git is read less often.** One setting, "Read git every" (five minutes unless you choose), sets how often the window asks git what each member's copy has committed, for the summary, the progress card and the test conveyor. A member's finished turn is still read at once.

**The window uses less processor.** With nobody at it the window drew itself about nine times a second; it now draws only when something has changed.

**Usage counts and crash reports.** The program counts days of use, installed modules, its own actions and agents, with nothing that identifies a person, and sends them every two days. It is on, with an off switch in Settings → Data and privacy; where your region or time zone points to Europe, or cannot be read, the program asks first. Crash reports go under the same switch and carry no machine id.

## 4.2.7 — 12 November 2026

**A double-click on the ☕ chip is one press.** It no longer lets the Mac go and takes it back in the same moment; two quick clicks end where one click would. Both of the chip's tips now say what holds no power assertion up: a closed lid still sends the Mac to sleep.

**After an update, the What changed panel no longer swallows the first press on the ☕ chip:** the press closes the panel and flips the chip.

**Rules belong to their project.** A rule you write in one project's card is kept for that project, and a director, a builder or a new hire of another project is never told it. A rule can also be kept for all projects: the Add field has a choice beside it, "This project only" or "All projects", and the rules for all projects show in every card under "For all projects". A director adds one with `team rule add --all`, so update the Director in Plugins; it needs this version.

**A director hears when you change the cap.** Pick a share of the weekly limit and every working director is told at once, not when it hits a refused hire.

**A director is reminded how much is left.** Every time the Watchdog looks in, it tells each director how much of the week and of the 5-hour limit is used, how much is left to your cap, and how many of its registered pieces are merged.

**A director is told when its work is not registered.** A piece handed to a builder without a registered piece does not count on the Progress tab, which then reads 0 %. The director is now told so, and how to register it.

**Notes carries its name and description in every language of the program.** Update Notes in Plugins.

## 4.2.6 — 11 November 2026

**Copying no longer crashes the program.** 4.2.5 could close itself while an agent copied to the clipboard many times in a row. vobuda now looks at the clipboard only when you press something, and only in the way macOS allows.

**The model menu always offers the newest model.** Every family, Fable included, is named from your account's own list of models, so the day a new model comes out the menu names it and runs it, with no update of vobuda. Until now Fable 5.1 stayed in the menu after Fable 5.2 had come out.

**Addresses of files and web pages.** An address like `file:///Users/…/page.html` that an agent writes as plain text is a link now. A click on an `.html` file opens it in your browser at once, without asking.

**The ☕ chip is a switch.** It stays on the top strip all the time: one press keeps the machine awake until you press again, the next press lets it sleep. You no longer go to Settings to turn it back on.

**The director's progress card tells the truth.** It checks what was really merged and looks over the list by itself every five minutes, so you no longer send screenshots to have it corrected. With a long list it opens at the bottom, on what is left, and a piece whose builder left says so.

**A cap on the weekly limit beside the card.** Left of "N% done" a drop-down from 5 to 100 % says up to what share of your weekly limit the director may work. It is the same setting as in the card's Team settings.

**Notes, a new module.** One list of notes for all your projects, behind a button at the right end of the top strip. It opens a panel over the window that you can make wider: notes are numbered, a press on one unfolds it, a press on its text hands it to the agent in front of you to start on. Say "add to the notes" and any agent writes there. Install it in Plugins.

**Modules cost less.** A module's panel that you cannot see — behind another tab, in a folded block — stops drawing. A long request a module gives an agent is pasted once, not up to three times, so you no longer pay for the copies.

**The director hires more cheaply.** Each member works on the cheapest model its part allows and asks a stronger model for advice only at hard points; the table of kinds of work, models and efforts is gone. The director's rules for checking cheaply are in the card's Team settings, one by one: switch each on or off, read or edit its text, and go back to the shipped text. Update the Director in Plugins to get both.

## 4.2.5 — 23 October 2026

**Remote work, a new module.** Pair two of your Macs by pasting a text on one and then on the other and comparing six words. After that the people a director hires can work on the other Mac: their shells, agents and tests run there, while the director and your own blocks stay here. It is off until you switch it on, and it has to be installed on both Macs.

**Paths in the output are links.** The switch for it is gone: a path an agent shows is a link on a plain click, and a click first asks where to open it. A path that lives in another project's folder is found below your block's folder and the folders above it, and one that was broken over several lines is joined into one.

## 4.2.4 — 22 October 2026

**The paths switch works at once.** Turn "Paths in the output are links" on or off in Settings → Terminal and the blocks already open follow it the next time you point at a path; you no longer have to open a new block for it.

**Monitor on a Mac without a battery.** On a Mac mini or any desktop the Monitor block no longer falls into its error page; it says there is no battery.

**The Director opens in your common folder.** A director always starts in your starting folder with no rules of its own. Once you name a project, it moves into that project's folder and takes that project's rules.

**Modules keep up.** Every 6 hours the program looks at the modules you have installed, and a newer one is offered in the strip under the tabs, to install in one press. The Plugins screen no longer offers a version older than the one you have.

**A calmer window.** Waiting on git, on the list of open ports, on a script or on a walk through a big folder no longer holds the window. The clipboard is no longer watched on the thread that draws it. A block you close leaves nothing behind in memory, and a fault in one terminal no longer stops the others.

**Safer settings.** The question history of a workspace no longer travels into the settings archive or the iCloud copy. Restoring someone else's archive clears the agent start lines and closed words it brings, and says so. A second copy of vobuda started on the same settings folder says so instead of fighting over the files. A settings file is on the disk before it replaces the old one, so a power cut leaves the old one or the new one, never half.

**Safer connections and reports.** The update check, a plugin download and a saved page speak only https. A saved page holds each file to 20 MB. The key that proves which block a command comes from is private from its first byte. A fault report drops tokens even when they sit inside JSON, in a web address or in a signed sign-in token.

## 4.2.3 — 16 October 2026

Plugins made for the previous version are offered in Plugins again.

## 4.2.2 — 15 October 2026

Tabs can be dragged to a new place; pinned tabs stay on the left.

Every team member's block shows the model it runs.

Most of the ways a plugin could reach your computer or home network are now closed.

## 4.2.1 — 8 October 2026

Bug fixes and Haiku 5.5 support.

## 4.2.0 — 7 October 2026

**A smaller download, one for each chip.** A Mac now gets the file for its own chip, Apple silicon or Intel, instead of one that held both, and the program inside is about a third smaller: its texts in forty languages travel packed, and the window no longer carries a second copy of them. Nothing was taken out to get there. The one-line install and the update pick the right file by themselves, and an installer taken for the wrong chip says so before it writes anything. The logos most often put on a button come inside the program; the rest of the set is downloaded a little after the first start and kept beside your settings, and offline the ones inside work as before.

**What an agent's update brings.** Updating Claude Code or Codex now shows what the new version changes, summed up in your language by your own agent. **What's new** beside the update shows it without updating.

**Nothing runs by accident.** A link to an app, a script or any other file a Mac would run is shown in Finder instead of started. A link is judged by where it leads, and macOS itself says what counts as runnable. What you open yourself in Files opens as before. The Claude sign-in token no longer shows in the list of running processes, and the window reads the agents' open ports straight from the system instead of starting a helper every few seconds: with ten agents open, milliseconds of processor a minute instead of seconds.

**The director's card.** "29% done" in the corner of a director's block says how much of the work you gave it is done, and how long the rest should take, as a range drawn from how long such work took here before. A press opens one card with everything the director has: Progress, Team, Rules, Queue, Board and Team settings, the whole of the old Director panel. Beside each piece of work stands the share of your weekly limit it has used, and under the time left, what the rest may still use and whether it fits your cap. A director is called from the **+** of the tab strip. Update the Director in Plugins to get the card.

**A question waits for you.** When the director or a member needs a decision only you can make, a still **?** stands on its tab, in its block's header and on the Dock icon until you answer in that block.

**Your rules.** Standing instructions for a project, such as "do not touch the website", live in the director's card under Rules. Every new member and every new director gets them first, and they stay until you clear them. The director can write down a rule you told it, but cannot change or remove one.

**Each director works behind a closed door.** A team's agents can no longer see or write to another director open on the same Mac; they talk only through their own team's mail. A tab holds one director, and another one opens in a tab of its own.

**A steadier team.** A director whose context is full writes a note for its successor before handing the team over. A failure the old director already heard is not told again, and a fix that reached the main line closes the piece that failed. A member's first task goes in once it is ready to take it, and is never sent twice. A tester the director names keeps that piece to the end, and work that is merged already waits for the director instead of going to a tester.

## 4.1.7 — 6 October 2026

Optimization of the program.

## 4.1.6 — 3 October 2026

**The window opens at once**, even while your settings are still coming down from iCloud Drive. It used to wait for every file, and on a Mac where iCloud had moved the team's saved roles off the disk that took two minutes. A role a director asks for in the meantime is fetched on its own.

## 4.1.5 — 3 October 2026

**Who needs you, at a glance.** `Cmd+K` opens on the agents that wait for you, the tab name always in view. The Dock icon counts the agents waiting. The board shows each agent's last line and how old it is, a status and a one-line note you can put on a block, a countdown before an agent's cache cools, and **Mark unread** brings a tab back later. Several rows of the board can be chosen at once.

**Menus of their own.** A tab has its own menu, and vobuda's menu shows shortcuts and icons, with lines that grey out and say why. The block menu keeps saved prompts and commands and the agent's sessions. A right-click on the file list opens a menu for that file, and **Show hidden files** is a checkbox there. A right-click wherever something is shown chooses whether it shows.

**Sleep a tab.** A tab you are not using can sleep and wake where it was, even after a restart, and in the nearest folder still there if its own was deleted.

**Continue in a fresh session**, with a handoff written for the new one. Past conversations are there for every agent, not only Claude, and Codex's own numbers are on its bar. Choosing a Codex model works again with Codex 0.160, and the agent bar is ready at once in a fresh Claude Code session.

**Review notes are drafts**, sent together in one batch, and they survive **Draw the interface again**. **Explain this** on a turn or a commit asks the agent.

**Copy without the frame.** Copying from a program drawn in the terminal drops its gutter, and programs that copy through the terminal itself (OSC 52) are heard.

**Focus you can see.** Blocks without focus can be dimmed, and the block focus jumps to flashes once.

**The Director, all in its panel.** Every setting of the team lives in the Director panel and is remembered: hide the workers' top and bottom lines, let the team open things beside its blocks, replace a worker when its context reaches a share you choose (30–100 %), the model and effort for each of ten kinds of work with an **Auto** button, a cap on the team's usage, the most agents at once (2–20), a watchdog with its interval, a conveyor that hands finished work to testers, and a progress board. Without the plugin none of it is shown. A new worker is trusted at once, and its copy's branch takes the name of its task.

**The team comes back** after a restart or a crash, each worker in its own conversation.

**A team's block does only what a short list allows**: it opens beside its own block when you let it, types only into its own terminal, and never closes your tabs, changes your settings or presses the window's buttons. Pressing an agent's button a second time asks before it ends a working agent.

**Smaller fixes.** New blocks open in the folder just chosen. The where-to-open bar and the fence's strip can be read on every colour. A block dragged onto the tab strip no longer comes up white. After **Draw the interface again** every terminal keeps its text and size.

## 4.1.4 — 26 September 2026

**Panels open by the dock.** Files, Monitor, Settings and the other panels open against the dock, and none of them folds another. The width you drag a panel to is remembered, blocks one over another share their column at one height until you drag the line between them, and a double-click on that line evens them again. Files opens as wide as what it lists. The widths remembered by earlier versions are dropped once. When a panel would leave an agent without its columns, the panels stack in one column, and the Terminal button opens a shell by the same rules.

**A row under every agent.** Under the terminal, beneath the agent's own last line, stands a row: the folder you are working in, a chip with a plus that gives the agent files or folders — several at once — **skills**, **commands**, **Side question** and **copy answer**. In its right-hand corner are the microphone, to dictate into this agent, and **Stop**, which is there while the agent works and sends the agent's Esc, never Ctrl+C. A different folder starts a new conversation there, after asking. **Project rules** in the Agent menu opens the project's `CLAUDE.md`. The skills are one flat list, folded into groups.

**Type like the Claude app.** While an agent runs in a block, `Shift+Enter` is a new line, `Cmd+Left` and `Cmd+Right` go to the ends of the line, `Cmd+Backspace` deletes to its start, a click puts the cursor in the message, and a selection there is a text field's: `Backspace` erases it, a letter replaces it, `Cmd+A` selects it all. It is Settings → Terminal, on for the vibe-coder and the beginner, off for the programmer. A plain shell is never touched.

**The agent's cache stays warm.** While the agent waits and you are away, a one-word side question shortly before its cache cools keeps it warm, for up to five hours after you last typed; it never goes over your unsent words, and the bar says why one is waiting. Settings → Agents turns it off.

**A side question of any length** is sent as a question, not left in the input as a paste and not put into the conversation.

**The director's team.** Every worker of a director now works in a copy of the project of its own. The Director's panel gives one account of the team — done, waiting on a decision, clashing — with **Bring the work back** and **Show the changes**; on the command line these are `vobuda team summary` and `team merge`. When two workers changed the same file, nothing is merged and the file is named. The specialists a director has created are kept and hired again by name, and the team survives a restart of its window.

**Past conversations.** Find one by a word from its name or first line, and give it a name of your own; the name is kept in vobuda, not in the agent's files. A conversation started by a pasted message is named by it, and the line under the list says how long Claude Code keeps them.

**A page saves a file only on your click**, in the Save panel. One that starts a download by itself is still refused.

**Design.** A right-click on the page picks the element and opens its card. Changes have a history with a way back and forward, unsaved ones survive closing the program and are never put back over changed code, and "only here" is saved where the element was drawn. **Edit my site** says what the road needs and starts the preview with its own command; **Build my site from this** is asked in the panel, built by your agent and checked against the copy. Only websites are offered, the three tools never run into each other, and the words have plain names — preview, marks, files.

**Reading aloud is gone**, with the dock's Dictate button. Dictation stays, in the agent's row and in the settings.

**Coming from the Claude app.** The guide says what is where, what comes over — the conversations of the app's Code tab are already in Past conversations — and what does not.

**Many smaller fixes.** The shortcut for the block snapshot is `Cmd+Shift+P` again and the plugins panel is `Cmd+Shift+E`. Installing and updating can take the package from the release on GitHub when vobuda.com does not answer, and updating vobuda runs in the background. A question that covers the agent's line no longer changes the permissions button, a notice sent in pieces is one notice, a window keeps its layout across a restart, and a menu opened before its items arrive is the height of its list.

## 4.1.3 — 24 September 2026

Minor bug fixes.

## 4.1.2 — 24 September 2026

**The window keeps its shape.** In 4.1.1, pressing Monitor beside a folded block, or opening one block too many, pushed the dock past the edge of the window, and a new block could be squeezed down to a thread. Now only what stands on the screen shares the room, nothing is drawn past the window, every block gets at least its smallest useful size, and what does not fit goes down to the strip, where one press brings it back. A dock taller than its window scrolls instead of squashing its buttons, and the monitor scrolls up and down only.

**The program is a third smaller.** Its binary ships without what only a debugger reads, and the Mac package comes straight from the site again rather than from a redirect.

**Settings are arranged by what you came to do.** Ten sections — General, Appearance, Agents, Protection, Notifications, Voice, Window and panels, Terminal, Buttons and keys, Data and privacy — listed down the left instead of tiles that took half the panel, and a row of icons in a narrow block. The language is the first row of General; dictation has a section of its own; the rare settings of each section are folded under "More settings", and a search that finds one opens it. A shortcut or a command that still names an old section opens where its rows are now.

**Your data in one place.** Data and privacy holds saving the settings to a file, restoring them, the copy in iCloud Drive as a switch you can see, and checking for updates. Searching "backup" finds them.

**The tabs come back after a restart.** The shells went on running when the window closed, and the window did not bring their tabs back. It does now by default; a settings file that held the old default is turned on once, and switching it off again stays off.

**The dock in captioned groups.** Start, See, Voice and Add-ons, with Agent as the one main button in blue, Settings and Help at the far end. Its side, the shape of its buttons and which ones to show are on a right-click on the dock.

**Tabs say what works in them.** A tab you have not named reads "Claude · site" or "terminal · shop", and a dot on it breathes while its agent works. While the Mac is kept awake a ☕ sits at the end of the tabs, and ⏳ with the hour while a limit is waited for; press either to turn it off or open its settings. The project's name stands at the left once you have more than one project.

**An agent's questions in your language.** When Claude asks whether to trust a folder, or whether it may run a command or change a file, a card lies over its block and asks in the window's language — "Yes, it is my folder", "Allow once", "Always allow in this folder". It presses the same keys you would; "Show it as in the terminal" leaves you the agent's own screen.

**One word for one thing.** A window's space is a project everywhere, plugins are add-ons, sessions are past conversations — in the window, the menus, the command line and the guide.

**A greyed button says why.** Rest the mouse on it and the reason is there; the same reason is in `vobuda ui`. In the Design plugin, Save names how many changes it writes, and after saving says "Saved into …" with a button that shows the file in Finder.

**For agents that drive the window.** Every control in `vobuda ui` has a name that stays the same in every language. `vobuda press` refuses when two things answer to one name, and answers with what appeared, went or turned on after the press.

**Smaller things.** Counts under the agents and elsewhere are in the forms your language has ("3 buttons", «5 кнопок»). "Back to how it shipped" in Window and panels puts back the monitor's readings too, and it no longer stands under the results of a search. A section's name wraps rather than being cut. With the tab strip turned off, the first block's header no longer sits under the window's own buttons.

## 4.1.1 — 23 September 2026

**A page can no longer give the program orders.** A site open in the Design plugin, or in any page block, could reach the program's own address and from there call any of its commands — open a folder, run something, write a file. Now a page is let through to exactly what it was given and nothing else; a plugin's panel cannot grant itself a folder; the window puts its helpers only into pages of installed plugins that work on one; and `vobuda set` writes only inside the settings folder. A page sent to the program's address shows that address in its bar instead of the site it came from.

**The model menu waits for the agent.** In the first seconds after an agent starts, a press on a model used to type into a terminal that was not listening yet, or do nothing at all. Now the menu says the agent is starting and keeps your choice until it is ready, then sends it; if the agent never gets ready, it says nothing was sent. The row lit as current is the one the agent is really on, and a row keeps its name when pressed.

**"Keep the Mac awake" shows what is really held.** The row in settings used to show an hour and no screen whatever was chosen, and a touch sent that over the real hold — the time went, the tick went, the screen was let sleep. It now shows the hold as it is and changes only what you changed. The hold can also be found by searching settings.

**Typing a number in settings no longer takes effect letter by letter.** Typing 5000 into Scrollback went through 5, and every open block cut its history down to five lines on the way. A number is written when you finish typing it, and the fields take the same ranges the settings catalogue promises.

**Text reads on every theme and every look.** A look laid over a theme could put its text on its own accent at about two to one; plugin panels drew their quiet text by transparency and kept the colours they were opened under. Every text is now held to 4.5 to 1 after the look is applied, panels follow the window's colours when you change theme, and the grey a shell prints for suggestions and hints is readable: Minimum contrast ships at 4.5. A settings file that held the old 1 moves to 4.5 once; set 1 again and it stays.

**Screenshots dropped into a block stay on this Mac.** Their copies are swept after a week and never go into the settings copy in iCloud Drive. Plugins do not travel in that copy either: each Mac installs its own, and a restore leaves them as they are.

**Saving a file you reach through a link writes the file, and the link stays a link.** Before, the save replaced the link with a plain copy. A working copy whose state git cannot read, or which holds ignored files, is kept rather than removed.

**The Director decides by itself, as the panel says.** It was started asking for a yes on every command. Its workers' reports reach it within seconds whatever the width of their blocks, a worker on Codex asking permission is heard too, a second director gets a name of its own, the panel shows a worker standing on a question as asking, and the Director's role goes when the plugin goes.

**The director's window stays yours.** What you type goes to the director, not to a worker that has just opened beside it. Workers share their column in equal parts, quick jobs open folded into the strip, and the director always keeps at least a quarter of the tab. Workers' reports wait until the line you are typing to the director is empty, so a half-written message is never sent or spoiled; and a worker's question is said only in the bar of the agent that asked, and not once it has been answered.

**The Design plugin, after a restart and on a copy.** After Quit and a new start it binds to the page on the screen, not to the folded site. The agent asked about a copy is given the copy's file, not an address it cannot open. Closing the panel with unsaved changes asks first. A question waits for a busy agent rather than being typed into its turn, and the panel lets the agent's question go when the agent leaves.

**Plugins are taken away cleanly.** Removing a plugin closes its own panels in every tab and no one else's; a failed update puts everything back instead of losing your work, and "your work was kept" says where. The catalog does not offer a plugin the window is too old for, and the daily check no longer makes a plugins folder on machines that never opened one.

**An agent keeps room to work.** Claude started beside a shell used to come up barely wider than its prompt, and every panel opened afterwards took more from it. A block running an agent now keeps a readable width, never under sixty columns, and takes it the moment the agent starts; a shell keeps room to work in as well. A new block is cut out of the widest shell rather than out of a panel, and the plugin catalog opens down an edge. When a row has no room left, its oldest panel, file or page folds into the strip instead of everything being squeezed, and the button of a folded view unfolds it rather than closing it.

**An agent that is not installed says so.** Starting an agent this Mac does not have names it over its block, with the line that installs it and a button that puts that line in the terminal.

**Settings are found by your words.** Settings are found by the words you use, in any language, from the window, the command line and MCP; "Back to how it shipped" puts back exactly what the section shows, to your profile's starting values.

**Smaller things.** "Read the answer out" reads exactly what you selected, in any block or page, even when the terminal redraws under it; a press while something is playing reads the new choice. Ligatures turn on and off in open blocks. Quit is named in the menu's language, and its question is no longer drawn under the designer. A red question mark leaves the tab when the agent that asked has gone. Reading a folder outside the project is called reading, not writing. The drop-down key registers only a whole shortcut. The answer to "how do you work" is kept. Two quick changes to settings no longer lose the first one. `vobuda send` into a block with no terminal says so instead of losing the words. The editor takes the keyboard as soon as its block becomes the active one. The floating settings card and the menu are opaque under every look. The agent panel's buttons are in your language. An address typed over a page that never opened opens there, rather than the refused one again.

## 4.1.0 — 23 September 2026

**A director runs the work for you (a plugin).** Install **Director**, press it, and press "Call a director": your own agent starts beside the panel as a manager, not a worker. Tell it what you need in your own words. Before anything is built it holds a meeting — the people it thinks the task needs, each forming a view before seeing its own — and comes back with what it understood, what it proposes and a few questions in plain words; work starts on your yes. It hires the workers the job needs, writing a role for any specialist you do not have, picks the model for each, and hands you the result. When a worker finishes, its whole answer reaches the director by itself; when a worker stops to ask permission, the director is shown the question and answers what is safe, asking you about the rest. The panel lists every director and its people as they work. One agent is enough, and nothing assumes a method.

**The Design plugin, run in by a second pair of eyes.** Its agent's whole answer reaches the panel even after the question about trusting a folder, and Codex's no longer arrives as half a line. Two designers in two tabs keep a page, a folder and an agent each. Saving a copy again writes in place instead of asking "Save As" every time, a saved copy stands on its own and opens again, and an address typed into a copy's block no longer wipes the copy off the screen. Words a site makes in code are said before you edit them and are never written over; the outline follows every change; the dev server of the folder you work in is found and offered by itself.

**The model menu names the model the agent names.** Opus 5.5 shipped and the menu went on saying Opus 5: the words under Opus, Sonnet and Haiku are now the newest model Claude Code itself was seen running, and the button reads the agent's own status line when its screen has scrolled the banner away.

**A window opened on a sleeping screen, or hidden, starts at its size.** Its first terminal used to come up two columns wide and stay so.

**Saving asks where, and the press is the asking.** The one step that cannot be undone is no longer taken in silence: Save opens the system's own chooser, with nothing in between — no question under the button, no second button, and no line naming the file it would write into. You pick the place and the program writes there; the plugin never reaches the disk by itself. A page of your own project is not asked — its draft belongs to the files it came from, and saving writes them.

**The Design plugin changes what was pointed at, not what is near it.** The words of an element are taken apart into their own runs: a heading of two halves offers two fields, and a colour lands on the one in hand rather than always on the first. Text filled with a gradient finally takes a colour. The field being worked in is outlined and scrolled into view — half the fields "did not work" only because they were below the fold. The palette no longer mixes the colour of letters with the colour behind them: one band per question, with a seam between this site's colours and the rest.

**Two buttons under the panel instead of one.** "Put it back" drops the whole draft, rather than one step of undo repeated on the right element in the right order. "Save" names where it is about to write before it is pressed: the copy's own file, or the very sources the draft is addressed to. And what was saved stops counting as unsaved.

**A copy lives its own life.** It can be copied again, it opens ready to be changed, and after a write it is really read again — the checking used to read the document from before the write and report every change as drawn differently.

**A plugin is entirely outside the program.** Nothing of it ships inside: a catalog, a download checked against its hash on install, and removal to the last byte. A refusal is shown on the catalog row, not only in the log. The dock button goes with the plugin and comes back with it.

**An agent driving the program is told what happened, not that it asked.** `vobuda press`, `vobuda type` and `vobuda point` reach a plugin's panel and the page being designed, and both of those draw in a webview of their own — so the command used to report the message leaving as the deed: `press "Open"` said `pressed "Open"` and exited zero against a panel in Russian that holds no "Open" at all. Now the webview says what came of it and the command waits for that: a press that reached nothing exits non-zero and names what is there to press instead, a control that is off says so, and a press that landed says that. An agent told "pressed" builds its next three steps on it.

**The Design plugin's agent answers in the panel.** You type what you want in the panel and the answer comes back there, under your question, the way a chat reads. Before, the question went into an agent's block and the panel told you to go and look — and when the window held no agent, one opened under the panel to hold an answer you then had to read somewhere else. The agent still runs in a block, because that is where agents run; a block started for a question folds itself away.

**"Read the answer out" reads what you chose.** Select a paragraph anywhere in a block and press it: those words are read, taken from the same place Cmd+C takes them from. With nothing selected it reads the last answer, as it did before.

**The Design plugin takes the window.** Pressing Design folds everything else in the tab down to the strip, so the panel and the page beside it get half each instead of whatever a shell left them; taking a copy folds the page it was copied from. Nothing is closed and nothing is ended — one press on an icon in the strip brings it back, which is also how you put the copy and the original side by side again.

**Any block folds.** Beside the cross there is a second button: the block goes down to a strip, and pressing its icon brings it back.

**A place for plugins, so the program stops growing for people who do not want what is growing.** A Plugins button on the dock opens a catalog; one press installs, one press takes away. A plugin is a folder with an opis and a page, and it runs in a webview of its own — the window's content policy could never have loaded one, and that turned out to be the better shape anyway: a plugin cannot touch the window, cannot bring it down, and cannot reach past what it was given. What it may reach is a numbered surface the window promises for that number alone; a plugin built for another number refuses to load loudly and completely, naming both numbers, because a plugin that half works is worse than one that does not open. Removal is measured rather than inspected — the settings folder is listed before and after — and a person's own work is moved aside and kept, never deleted by a cross. A plugin nobody installed costs nothing: no code in the package, no button in the dock, and the programmer looks' set exactly as small as it was.

**The first plugin: Design.** The site you are building opens beside the agent, you point at something with the mouse and say what you want, and it changes while you watch. Colour, size, spacing, font, alignment and radius are arithmetic — instant, and they never reach a model. Meaning goes to the agent, and its answer arrives as a change you can undo like any other. Nothing reaches a file until you say "keep it"; then the page comes back from the real code, and anything that was drawn differently from the draft is named rather than quietly absorbed. Astro first, Next.js with Tailwind beside it, and everything that knows what a framework is lives behind one boundary two functions wide.

## 4.0.6 — 19 September 2026

**Every effort pill, on every model, for both agents.** 4.0.5 said the effort button changes the effort. It did not: pressing every one of the twenty-nine pills on a live window found three rows that had been dead since the day they were drawn, and one more failure on every row. `default` is not a model — it is the word for whichever model Claude Code recommends, and the agent answers it by naming the model it resolved to, so the row was never confirmed, the level was never sent, and each level pressed on it was recorded as one that model refuses: the row went dead one press at a time. Fable and Opus-with-a-million-tokens went the same way for a different reason — their row sends an identifier out of Claude Code's own list, `claude-fable-5-1[1m]`, and the agent answers `Set model to Fable 5.1`, which shares no word with it. And the first press onto any row whose model has to change lost the level, because Claude Code is redrawing its own switching question when the line arrives. A row is now met by the words written on it, the alias for the recommended model by the agent's own answer to it, and a level that does not arrive is written once more.

**Codex has a model menu that works.** It never had one. The menu sent Codex `/model gpt-5.6-luna high`, which Codex does not take as a command at all — the whole line goes to the model as a prompt, and the model answers it. Once, after searching the web, it answered «Model set to gpt-5.6-luna with high reasoning. This level is supported by the model», and nothing had changed: a confirmation invented, paid for in tokens and a web search. The menu now does what a person does — opens Codex's own picker, reads the rows and presses the number Codex gave the row it wants. Nothing is pressed that was not read off the screen first.

**Each Codex model offers the levels it has.** Codex keeps a different set per model — six for `gpt-5.6-terra`, five for `gpt-5.6-luna`, four for `gpt-5.5` — and the menu drew one model's set under every row, so `max` sat on a row that has never had it.

**The model button says what is running.** It showed whatever had just been pressed until the reading caught up, so it read `sonnet` — the word a command takes — beside `Haiku 4.5`, the model still in force. And the tooltip the system drew over a model row covered the very pills underneath it.

## 4.0.5 — 18 September 2026

**The effort button changes the effort.** Pressing `ultracode` or `xhigh` on a model's row changed the model and left the thinking where it was — and lit up all the same, so the window said one thing and the agent did another. Three faults made it. The two commands went into the terminal back to back, and the second arrived while the agent was still being handed the first, which swallowed it. The button was lit by the press rather than by the agent. And the reader could not see the lines Claude Code actually prints today — it knew the opening banner and `Using <Model>`, not `Set model to <Model>` and not the `◉ xhigh · /effort` hint — so nothing could have confirmed a choice even if it had wanted to. Now the model goes first and the effort only once the agent's own line reports the new model; a row that names the model already running sends the effort alone; and the button looks pending until the agent says the level is set, rather than claiming it in advance.

**Two windows are two windows.** In this toolkit a listener that names no window is reached before any filter, so addressing an event to one window was politeness and not delivery: everything went everywhere. Dictation was typed into the active block of both windows at once. The question before quitting stood in both, and answering one left the other standing. An agent that finished rang, badged and read aloud in both. A page an agent asked for opened over somebody else's work while the window that asked got nothing. The tabs menu listed the last window that spoke while Cmd+1 switched in the window in front, and a window with no waiting work of its own released another's hold on sleep. Every message now names the window it is for and every listener checks; one rule answers whose a thing raised in a block is, and a command nobody comes for within half a minute goes to the window in front rather than sitting in the queue for ever.

**The commands menu opens over one block.** Two agent blocks side by side and the menu of the agent bar — and the "ask in passing" field — were drawn twice, each over the other's content. Which menu is open was kept as one bare name for the whole window, and the bar is drawn over every agent block, so all of them opened at once; a tab that is not in front is hidden rather than closed, and a menu leaves through a portal where "hidden" does not reach it, so the hidden tab's copy came down over the tab in front. The same flatness restarted every agent in the window on one press and opened the find bar in every file. Everything that belongs to a block now names its block.

**No time where nobody wrote.** The column beside a block showed the minute the block opened on rows nobody had written: a window replaying the history it kept, a block coming back to the front, a reflow after a resize, a program taking the whole screen, a `clear` and a repaint, a theme or a font changed under it. A row dated by when its text first appeared took the current minute from every one of those. A repaint is now something the column is told about, and a screen taken in by a repaint is dated not at all — while what the agent really writes keeps its own minute.

**A flood past the scrollback leaves a column that still says something.** 4.0.2 said this was fixed. It was not, and the line of proof under it had not been read since the rule it stood on changed. A flood sweeps the lines the markers stood on off the top, so the marker left over names a row above the screen and every visible row reads as more of the same moment; and a flood begins sixty lines inside one millisecond, so two beginnings a thousand lines apart carried the identical time and the second read as a continuation of the first. The newest row that holds something now takes a marker when a write leaves the screen without one, and a beginning is told from a continuation by the line its marker stands on rather than by the clock.

**Smaller:** the events file is no longer read whole every time a line is added to it; reading the account's limits no longer holds up the thread the window draws through; two long lines written in one breath cannot land their returns in the other order; `vobuda guard` sees `../../etc/passwd` and `~/x` as the addresses they resolve to, which is how their absolute twins were always judged; an installer printing "press enter to continue" is no longer read as the agent being busy; the week's share is counted when the numbers arrive rather than a moment before; and the prompt log is bounded at six hundred instead of growing for the life of the session.

## 4.0.4 — 17 September 2026

**The input line no longer says when the window opened.** Under an answer written at 15:40, the line you type into read 05:33 — the minute the block had started, ten hours earlier. A full-screen program places its cursor and begins no lines, so the column dates a row by when its text first appeared; the input line's text has not changed since the block opened, and that is the moment it answered with. True, and useless. The cursor's row now shows its time only while it is the newest thing on the screen: the line a program is writing this moment keeps its time, and an input line waiting under an older answer shows nothing.

## 4.0.3 — 17 September 2026

**The Integration button no longer sends the agent the tail of its own brief.** Pressing it put a fragment into the block — "re, then carry on." — and nothing else. The brief is many lines, and the press wrote it straight to the terminal, so every newline inside it was an Enter: the agent was sent the brief a piece at a time, and what was left in its input when the return arrived was the end of the last line. The message now goes in as a paste, which is what tells an agent where pasted text starts and ends, and the return follows on its own.

## 4.0.2 — 17 September 2026

**The update strip no longer offers the version you are running.** After updating from the strip, the new copy read the record the old one had written — "4.0.0, latest 4.0.1" — and took that for its own version, so 4.0.1 offered you 4.0.1. The running version is now read from the program itself on every road. Two smaller things from the same minute: the reason of a failed install is what the installer complained of, not its last line of chatter; and the hide button on that failure works.

**No more red boxes on ordinary letters.** Claude Code draws its screen by placing the cursor and never types the space between two words; the marks read that cell as nothing, ran every word of a row into the next, and took "Проект vobuda" for one word with three letters swapped from another alphabet. An unwritten cell reads as the space it is now. The rule for a swap is stricter — a Russian ending on a Latin name, "GitHubе", is an ending — a no-break space counts between two words and not beside a bullet, and the pill counts what is on the screen, not how many times a status line was redrawn.

**The time stands beside what was written, and beside an agent too.** Two faults in the column of 4.0.1. It put a time on every row it could reach — every row of a paragraph, and every blank row below the last line, so a shell holding one prompt carried the same minute down forty empty rows. A row now carries a time when it holds something and begins what was written in that moment; the rest of a paragraph and the blank rows carry nothing. And beside an agent the column was blank altogether, because it took its markers from line feeds and Claude Code sends none — it runs on the alternate screen and places its cursor. Beside a full-screen program a row now shows the minute its text first appeared, so a whole answer carries one time and a line added later carries its own; the history a window replays when it opens stays blank, since when it was written is not known. A flood past the scrollback no longer leaves the column blank behind it either.

## 4.0.1 — 16 September 2026

**A restart after an update saves your files first.** The restart the strip offers goes through without the quit question — that was the fix of 4.0.0 — and the question was the only thing that counted a file typed into and not saved. Now every window is told to save before it is told to leave; nothing typed ends with the old copy.

**A copy with commits of its own is never removed.** A copy of the project is removed when its last block closes and it holds nothing the project lacks. "Lacks" was counted against the project's current branch, and a project checked out at a commit has none — so the count read zero, and a copy with unmerged commits went with them. The count is now against the commit the project is on, which is always there; when even that cannot be read, nothing is removed.

**Two windows saving one file no longer trip over each other.** Every file of the settings folder is written aside and renamed into place; the aside name was one per file, and two windows writing at the same instant shared it. Each write now has a name of its own.

**The awake holds survive a crash mid-write.** The one file of the folder written in place is now written aside and renamed like the rest.

**A run block closes under fish too.** The block types the command and then a line that reports its exit code — spelled `$?`, which fish does not have: fish refused the whole line, the command never ran and the block never closed. The program now asks which shell it starts and spells the code the way that shell does.

**`vobuda run` keeps your quotes.** `vobuda run grep 'a b' f` ran `grep a b f`: the arguments were joined with spaces. An argument with a space or a quote in it now reaches the block in single quotes, which every shell reads alike.

**A long line is long in letters, not in bytes.** A command of 61 Russian letters was treated as a long line and had its Enter typed apart; the count was in bytes, and a Cyrillic letter is two.

**An open file takes a new theme at once.** A theme or a font changed in the settings left every open file in the old colours until it was closed and opened again; now the change reaches the open view, and the cursor stays where it was.

**A tab remembers where you were.** Switching to a tab and back landed in its first block, every time; now it lands in the block you left, and a block moved to a tab lands beside that one.

**"5 min ago" in your language.** The list of past conversations carried that one English line beside every entry, in forty languages. The four spans are in the dictionary now.

**The settings say where a site opens, in the right words.** A site remembered as "in a new tab" or "in its own window" was listed as "In the browser".

**A new agent never overwrites another.** With `agent1` and `agent3` left after a deletion, "New agent" made `agent3` again and wrote over the survivor; it takes the first free name now.

**999 999 tokens read "1M", not "1000k".**

**An older settings file keeps every default.** A file naming one field of a section — the voice, the pages, the limits — used to lose the rest of that section's defaults silently; every section is topped up now.

**A signal from a block marks that block's tab.** `vobuda signal done` — and through it the agents' hooks — marked whatever tab was in front; the signal now names the block it came from. And one rule for the sound: silent while you are looking at that tab, quiet in quiet hours, off with signals off — the same on every road a signal takes.

**Read-aloud reads the agent that finished.** With two agents it read the block in front, which was the wrong one half the time.

**The MCP server names the version that installed it.** It carried a copy of its own, bumped by hand — and on the day 4.0.1 began it still said 4.0.0.

**The effort button names its own model's effort.** With settings for both `claude-opus-5` and `claude-opus-5[1m]`, "opus" could show the other one's; the exact name wins now, and a Codex profile's model is no longer read as the default.

**A page reopened on the same block says so when it never loads.** Only a page made fresh was watched; a second address that never arrived left a blank and no word.

**Smaller:** the menu's memory is written once the menu is on the window, not before; a file git reports as a copy no longer leaves a mark on its source; the first disk reading is no longer the total since boot; a refused dictation phrase no longer leaves the microphone running.

**The time beside every line.** An agent writes screens of text and nothing says when; scrolling back, a line from the morning looks like one from a minute ago. A column beside the block now shows the minute each line was written — bright where the minute changes, the seconds under the mouse — and stays out of every copy. Under the terminal's settings, on by default.

**The invisible in the text.** What a machine can put into a text and an eye cannot see — zero-width characters, special spaces, soft hyphens, direction marks, hidden tag characters, a letter of another alphabet swapped into a word — is marked over its cell and counted on the block's header; the pill lists the kinds, copies the text with the hidden taken out, and hands the selection to the agent to be rewritten as a person would write it. A model's typographic habits are counted apart as tells, never as a verdict; a watermark nobody can see without its key is not looked for. Under the terminal's settings, on by default.

**Show in its folder.** A picture, a document or a file open in a block has a button that opens Finder at the file's folder with the file selected — to copy it, move it, or see what lies beside it. Before, there was only "open in the system".

**A folder's link opens the folder.** Pressing the path of a folder in an agent's answer opened an editor that could only say it was a folder; now the folder opens in Finder, and a file opens in the block as before.

## 4.0.0 — 16 September 2026

**The restart after an update starts the new copy.** Updating to 0.3.13 installed it, the strip offered a restart, and the copy that kept running was the old one — with the strip asking again: the restart asked the program to quit, the quit waited for its question about the work still running, and a second later the system was told to open a program that had not gone, which only brought the old one forward. The restart now goes through without the question, waits for the old copy to end, and only then opens the new one.

**The numbering starts again at 4.0.** After a day with 0.3.12 and 0.3.13 one after the other, and a Linux package rebuilt under the second, the count begins clean here.

## 0.3.13 — 15 September 2026

**A setting is found by what it does.** The settings screen has a search field: type "pasted key", "font", "notice" or the key as the file spells it, and the rows that match are listed with their section, their title and a line about what they do; one press opens the section and lights the row. Every setting has such a title and line now, in the window's language.

**Four things the window did have a switch.** Right-to-left drawing of a row, file paths made into links, the question of where a page opens, and the system notice when an agent finishes each have a row of their own; before, the only way to turn one off was a text editor.

**The command line knows the settings.** `vobuda settings list` names every setting with its meaning, kind, choices and current value; `settings set <key> <value>` changes one, and the window applies it at once. A value of the wrong shape is refused with the reason, so a setting is never set to a word the program does not know.

**The program is a set of tools for the agents.** `vobuda mcp` is an MCP server, registered with Claude Code and Codex at start: the settings by meaning, the actions by name, the screen by what is on it, a screenshot, a wait, the log. "Make the letters bigger" or "stop blocking my keys" said to the agent now ends in the setting changed, not in a path to click.

**An Integration button on the tab bar.** One press puts the links for both agents in again — hooks, status line, skill, MCP server — and tells the agent in this tab, in its own input, what the window can do and how to ask. For an agent that was already running when the program was installed, or a person who wants to be sure.

**Quit asks once.** With a project window per project, quitting put up "something is still running" in every window, one after another, and only then closed the program. Now the one question comes up in the window you are looking at, with every window's running work and unsaved files in its list; Stay keeps everything, Save and quit saves in every window.

**On Linux, the menu at the top stays open.** The bar was rebuilt ten times a second by the settings watcher, and on GTK a rebuilt bar closes the menu you had open; people saw menus that vanished under the pointer. A menu is now rebuilt only when the language, the shortcuts or the tabs changed. (Linux packages rebuilt under this number.)

**On Linux, Quit quits.** The Quit item had no action at all on GTK, so Ctrl+Q and the menu did nothing. It now asks the core for the exit, which asks its one question first. (Linux packages rebuilt under this number.)

**The command line hears a project window.** With a project window in front, `vobuda ui`, `press`, `type` and `shot` waited five seconds and heard nothing: the window in front took the command and answered into its own state file, and the command line read the main window's alone. An agent working in a project window can drive it again.

**A page opens on the server's port by itself, in a second and a half.** Starting a server and pressing Enter opened the page six seconds later, or not at all: the three quick looks after Enter all read the same one-second-old list of processes. The looks are spaced so that at least one sees a fresh list.

## 0.3.12 — 15 September 2026

**Hebrew and Arabic read right to left in the block.** A Hebrew word typed after a prompt came out backwards, and switching the keyboard did not help: the terminal drew each letter at the column it was typed in and knew no right-to-left. Every right-to-left run of a row is now drawn as one piece, in reading order, and Arabic letters take their joined forms. What the shell, the cursor and the copy see is unchanged.

**A font that has those letters.** No monospace font on a Mac carries a Hebrew or an Arabic letter, so they came from whatever the system found, one squeezed glyph per cell. The program now ships Cascadia Mono for exactly those letters; your own font still draws everything it has.

**The model button no longer reads a file name.** On a Claude Code block it once said `its-420.png · xhigh`: a line that happened to have the shape of Codex's status line was read as one. Each agent's screen is now read by that agent's shape only.

**A review of the whole program, and fourteen faults from it.** On 15 September the whole program was read end to end — the window, the core, the command line and the hooks — for faults of the kind above and for plain logical ones. The ones confirmed are fixed here; the rest are written down with the contracts.

**A fresh shell no longer carries the agent's session.** Claude Code began exporting one more variable about the session that started the program, and every shell in a block inherited it. The live sweep caught it; the list knows the name.

**Past conversations and the limit's return are found under a folder with any name.** The agent names a project's folder with a dash for every character that is not a Latin letter or a digit; the program replaced only three, so a project under a Cyrillic folder — or one with a space — had no past conversations to show and no transcript to read the limit's return from.

**A core crash is recorded again.** A second hook installed at start replaced the one that writes a panic down as a fault; the panic reached the log and never the report.

**A setting turned back on survives an update.** The one-time step that turns off "restore the session" ran for every file below the current version, not only for files from before it.

**One busy flag per block, not per window.** With two agents open the window's one flag flipped between them every second, wiping every badge; now the flag is the block in front's, and an agent that resumes clears its own tab only.

**The files panel walks on from a folder it was sent to**, and a deleted folder no longer sends it in circles. The folder you walked to is the one that comes back with the session.

**Quit asks about an unsaved file.** It asked about running work alone; with idle shells and an edited file it ended the program without a word.

**A shortcut can be recorded again.** The keys screen took the modifier itself as the whole combination and wrote `cmd+metaleft`.

**A merge that conflicts puts the project back as it was**, instead of leaving conflict markers and a merge in progress behind one press.

**A file in another encoding is refused, not rewritten.** Opened leniently and saved, a Windows-1251 file lost every letter outside ASCII.

**Putting a snapshot back leaves the index alone**: nothing that was untracked comes back staged.

**"Bring the page back" brings back a page that left**, never one still in the layout beside it.

**Stopping the agent finds the agent**, by what the process is now and on every branch of the tree, not by the name it was born with.

**The panel resumes a conversation the agent's own way**, from the file that declares it, and in a block of its own when the block in front is busy.

**Prompt marks in bash sit where they belong** when your profile has a precmd of its own: selecting a command's output no longer starts at the prompt above it.

## 0.3.11 — 14 September 2026

**The update notice is back for Claude Code and Codex.** The daily check looked for both where the app itself was started — Finder's four system folders — and found neither, so it said nothing while both fell releases behind. It looks where your shell looks now, and the line it offers matches the way the program was installed: npm, Homebrew, or Claude Code's own `claude update`.

**An agent installed after vobuda is wired too.** The hooks and the status line were set up once, on the first start, and an agent that was not there yet — or had never been run — was skipped for good: no numbers under the bar, no signal when it finished. They are set up the moment the agent is there, and again just before the window starts one.

**The files panel does not go blank when its folder disappears.** A folder renamed or deleted under the panel left it showing nothing at all. It moves up to the nearest folder that still exists and says which one is gone.

**The model menu offers what your account has.** A model out of Claude Code's cache — Fable on a Pro plan — was on the list, and choosing it was an error. The list is checked against your account's own limits now.

**The restarted program comes back in front.** After an update the program came back behind every other window, and looked as if it had not come back at all. It comes to the front.

## 0.3.10 — 8 September 2026

**A page asked for from another window opens.** Every command carries the block it came from, so that an agent showing a file puts it beside its own work. When the sender was in a *different* vobuda window — which is exactly what happens when an agent working in one window drives another — the page was split off a block this window does not have, and nothing opened at all: no error, no block, nothing to look at. It opens beside the block that is here now.

## 0.3.9 — 8 September 2026

**vobuda runs on Linux, and on far more of it than before.** A `.deb` and an `.AppImage` for both Intel and ARM machines. The AppImage needs nothing installed at all: make it executable and open it — the webkit it draws with travels inside the file. Built on Ubuntu 22.04 rather than Debian 12, which is not a detail: a package runs on the system it was built on and everything newer, never on anything older, and the old base quietly left out Ubuntu 22.04 LTS — the commonest desktop Linux there is, supported until April 2027. It now opens on Ubuntu 22.04+, Debian 12+, Fedora 36+ and openSUSE Leap 15.6+.

**Nothing is offered that your system cannot do.** Dictation and reading aloud are macOS speech services. On Linux and Windows their buttons are gone from the dock, their items from the menu bar and their section from the settings, instead of sitting there doing nothing when pressed.

**The first question no longer leaves an error in the terminal.** Answering "keep it here" sent the shell `cd '~'`, and quoted like that it means a folder literally named "~" — so the shell answered "No such file or directory" under the very first prompt. It goes to the home folder now, and a folder with a space in its name still works.

## 0.3.8 — 8 September 2026

**Commands come back twice as fast.** A command run from the command line took 600 ms to answer; it takes 281 ms. Most of that was the program waiting on itself — reading a file twice a second, and sleeping four hundred milliseconds before typing anything into a fresh block on the assumption that a shell needs the time. A shell that has written its prompt is ready, and it says so by writing.

**Output arrives three times faster.** Everything a command prints, from the shell to the screen, at 3.8 MB/s where it was 1.1.

**Snapshots have one switch instead of three.** How many to keep and how large a folder may be were questions nobody could answer from a screen; they keep sensible values and live in the settings file.

**Quiet hours read straight.** The clocks, "all day" and the seven days line up where you would look for them, and each interval can be taken away.

## 0.3.7 — 8 September 2026

**Updating happens inside.** The installer no longer opens a terminal of its own for you to watch: the program updates itself and says one thing — installing, then restart. What the installer said is in the log, where it belongs.

**Restarting is one question, and it is the same program that comes back.** With several windows open it used to ask about each of them in turn, and then start a second copy beside the one that quit. It asks once, the windows come back as they were, and the program that starts is this one.

**No offer of the version you are already running.** The daily check kept what was true when it ran, and went on offering an update that was already installed.

**A dragged screenshot survives the drag.** The thumbnail in the corner hands over a file the system deletes a moment later; it is kept now, and the agent gets a file that is still there.

**A picture reaches the agent as a picture.** Paste or drop a screenshot into a block where Claude Code is working and it arrives the way it used to — one line in the input, and the picture read with the turn — instead of a long path typed into the prompt.

## 0.3.6 — 8 September 2026

**The window stays where you left it, if you say so.** A finish elsewhere used to bring the window to the tab that finished; the signals settings now decide whether it does. Turned off, the badge lights up and nothing moves — which is what you want when you are working on another screen.

**What an agent shows opens beside its own work.** Ask an agent to show a file, a picture or a page and it appears in *its* tab, not in whichever tab you happen to be reading. Every block's shell carries its own name, and the command line puts it on the command.

**Quiet hours, said as many times as you need.** The hours are a list now: each entry with its own times and its own days, and a day can be named whole — the weekend quiet from end to end, the weekdays quiet only at night.

**The window can be worked by name.** `vobuda ui` lists everything on the screen — what it is called, what kind of thing it is, how it stands; `vobuda press <name>` presses one; `vobuda type` and `vobuda key` fill a field; `vobuda shot` photographs the window; `vobuda wait` waits for the window instead of guessing. An agent can now check its own work without asking you to click.

**The night's waiting says what it did.** Whether the window wrote "carry on" to an agent after a limit, or the agent carried on by itself, is in the log and readable the next morning.

**A question about reading a file has words.** When an agent stops to ask before reading a file outside the project, the bar says so and names the file instead of only "waits".

**The archive for a developer leaves your machine behind.** `.claude/settings.json` — the paths and permissions of *this* machine — stays out of it, and the README says so.

## 0.3.5 — 7 September 2026

**A block is a copy of the project.** Open a block in a copy and the agent works in a git worktree on its own branch; the copy goes when its last block closes, unless it holds work nobody has taken.

**Any program signals through the terminal.** A build, a test run, a script of your own: OSC 9, 99 and 777 mark the tab and ring the same bell an agent does, with no hook to install.

**The shell's own prompt marks.** Jump from one command to the previous, select what a command printed, and see a failed command's code on its own line at the right margin — press it and the agent explains the error in plain words and names one thing to try.

**The ports a block listens on, on its header.** Start a server and `:3000` appears; press it and the page opens where you say.

**Asked where a page opens, everywhere.** The port button, the page that opens by itself, "Open a page", a link in the terminal, a pull request and the agent's own browser all ask once per site: here beside the work, in a new tab, in a window of its own, or in the browser — with "remember for this site".

**The shell outlives the window.** Quit, update or crash, and what runs in a block carries on: a keeper holds the shell and the agent, and the blocks come back to them.

**A block over SSH.** Open one by the host's name and the block is a shell on that machine.

**`vobuda events`.** What changes in the window, one JSON line each, followed as it happens; and the whole command line is documented, with a page on what the program does with your machine.

**Pictures in a block.** Sixel and the iTerm2 protocol are drawn where the command printed them.

**Measured before it ships.** Every release carries its own numbers — memory, the delay from key to letter, redraw, search, ligatures, pictures.

**A snapshot before every turn, and "put it back".** The project folder as it was before the agent's turn, and one press to have it back; the snapshots wait in the files panel under "before".

**The fence.** The agent's writes and deletes outside the project folder are refused, "never delete" refuses every delete, and a red line says what was stopped and by which rule.

**The agent's question, in words.** While an agent waits on you, the bar says what it is asking for in a sentence rather than a tool name, in the danger colour when it wants to install, delete, reach the network or use `sudo`.

**What changed, in words.** The files panel says what the agent touched in a sentence, and names in the warning colour anything that looks like your data.

**"My app".** The first time a block starts listening on a port, a page opens beside it on that address; "Show the agent this page" hands the agent a picture of what you see.

**The guard for keys.** A key pasted into a request is stopped before the agent sees it, and a key the agent writes into a file that ships is refused with where to put it instead.

**"What does this mean?"** The failed command's output goes to the agent as a question beside the work: what the error means, and one thing to try.

**The way out of the fix loop.** When the same file has been edited three times in ten minutes, the bar says so and offers the snapshots.

**The limit in words.** After a turn the bar says what share of the week — or of the five hours — it took, and when the tightest limit of your account is nearly spent and returns within the hour, that waiting is cheaper than starting.

**Every limit of your Claude account, in a menu.** Press the limit on the numbers line: the session, the week for all models, and the week of each model by name, with the one counting against you now marked. Settings → agents → The limits turns it off.

**"Put it online", "Put it on GitHub", "Pack for a developer".** Three items in the File menu for the person who built something and wants it out of the folder: the steps handed to the agent under your own account, a private repository through your own `gh`, and an archive with a README on top — with every file that carries a key left out of it and named.

## 0.3.4 — 6 September 2026

**The update goes to the end.** After the installer finishes, the window sees the new version on disk and offers the restart on a strip that cannot be closed away; with nothing running it restarts by itself after ten seconds, "not now" holds it. The restart now actually starts the program again.

**One copy of vobuda.** The install line puts the package where vobuda already is, the running copy first, and removes a second copy left by an earlier install; a fresh Mac gets your own Applications folder, with no password.

## 0.3.3 — 6 September 2026

**The file panel follows the agent's hand.** A file the agent writes shows up, with its git mark, the moment it is written, not at the next poll.

**A failed turn says so.** When Claude Code's turn ends on an error, the light says "failed" and which error, with the message under the pointer, instead of "waiting".

**The block's folder follows the agent.** After the agent's own `/cd`, the file panel and everything that reads the block's folder mean the new place.

**The prompt cache on the numbers line.** "cache · cools in 4m", in the warning colour within five minutes of cooling, "cold" when it is; the hit ratio and the last miss's cause under the pointer.

**The agent's own wait, offered.** When Claude Code stopped on a limit without starting its own wait, one button opens its menu for waiting it out; the window's wait stays the backstop.

## 0.3.2 — 6 September 2026

**Claude Code's own continue comes first.** When Claude Code continues a task by itself after a usage limit, the window's wait stands down and the night's record says so; the window's line goes in only if the agent is still waiting three minutes after the reset, or at once when Claude Code says its own wait ended. Its three notifications about that no longer ring the waiting bell.

**A tab's task name is given once.** A tab named by its task keeps that name until the agent is gone or you rename it; it no longer follows a session name that appears a minute later.

## 0.3.1 — 6 September 2026

**A status line of your own named like ours is kept and called.** The link into Claude Code took any script called `statusline.sh` for its own, so a person who had one saw no numbers line under the bar and no chain to their line; ours is now told apart by its whole path, and theirs is remembered and called after it.

**The same rule for every link.** A Codex `notify` script of yours named like ours is chained rather than replaced, a `notify_…` key of yours is not mistaken for the `notify` line, and a hook you typed by hand as `vobuda signal …` or `vobuda ask` stays where it is; only the lines the window wrote are the window's to clear.

## 0.3.0 — 6 September 2026

**A long command in the shell signals its finish** like an agent: the tab wears a badge, a sound plays, and when the hands are off the keyboard and the mouse the window goes to it by itself; the badge stays until the first key or click there.

**vobuda run.** An agent runs a command in a block of the window, where the person can watch, and gets the exit code back. A block whose command worked closes by itself, a failed one stays with its code; a setting decides.

**Quiet hours, by weekday.** Between the hours and on the days ticked, a signal marks its tab and makes no sound and no notice.

**Hold to talk.** The dictation key held while speaking, let go to send.

**The local models, from the machine.** Ollama's bar lists what is installed; choosing one restarts it with that model.

**The update in place.** The install line runs in a kept block, and the strip offers the restart.

## 0.2.10 — 6 September 2026

**The board of agents.** One press on the light of the bar opens the board: every agent in every window, the waiting first, with what each waits for; a small number beside the light says how many other agents the window holds.

**Tabs named by the task.** A tab nobody named says what its agent is doing, from the session's name or its first request; a request that is only a picture gives no name.

**btw: a question beside the work.** A button on the bar takes a question and hands it to Claude as its own side command, while it works, without disturbing the task.

**What the agent changed.** The file list wears git's marks, "changed N" beside the search shows the marked files alone, and a file's changes open as a block, hunk by hunk, refreshed while the agent edits.

**Recent folders**, offered where a folder is asked for.

## 0.2.9 — 6 September 2026

**A picture opens as a picture.** A screenshot, a chart or a PDF the agent makes opens as a block beside it, fitted to the block; at its own size it is dragged with the mouse and scrolled with the wheel.

**A document opens as a page.** Any Markdown file reads as a page beside the block, with a table of contents for a long one, A− and A+ for the size, and links that lead somewhere.

**A screenshot pasted into a block becomes a file** whose path is typed for the agent.

**Paths in the output are links** to the files they name, at the line, in any alphabet.

**The agent knows what to show.** At the start of every session Claude Code is told, through its own hooks, that it runs inside vobuda and how to open a picture, a page, a file or a web page beside itself; Codex reads the same words from its instructions file. Nothing to mention in a request, no path pasted into the chat.

**Documents do not squeeze the agent.** Pictures and pages take at most two thirds of the row; the block that works keeps the rest.

## 0.2.8 — 6 September 2026

**The agent's numbers on a line of their own.** Under the bar: the model, the context with a bar and a percentage, the five-hour and the weekly limit with how much is used and when each resets. A fresh session shows the account's limits from the newest status line of any session, and its context as 0 %.

**The light tells the truth.** It says "compacting" while Claude compacts its context and counts the helpers it has running; when no end arrives it lets go of "compacting" after ninety seconds instead of five minutes.

**The branch, the copy and the pull request on the block's header**, read from the folder the agent works in, and what Claude's own auto-continue means, said plainly.

**The effort inside the model menu.** Rest on a model and the efforts appear beside it, low to ultracode, the current one lit; one press chooses both. The models and the efforts are named as Claude Code names them in its own picker, and the separate effort button is gone.

**The bar's lists are drawn over the window**, not inside the block: a menu is whole at any width, and a long one scrolls.

**Every button on the agent bar says what it does** under the mouse.

**A settings folder that holds our earlier Claude menus gets the new ones.** A list edited by hand stays as it is.

## 0.2.7 — 5 September 2026

**What is copied is what was selected.** In a block with an agent running,
Cmd+C sometimes gave a strip of the agent's frame instead of the selected
line: the agent repaints its screen in place, and the copy read whatever was
under the selection by then. The text is now taken the moment it is selected
and kept until the selection is dropped.

## 0.2.6 — 5 September 2026

**Copied text arrives as itself.** Text taken out of a block by the program's
own copy — a selection with copy-on-select, Copy in the menu, the block's copy
button, a panel's copy button — reached Telegram and ChatGPT as «–Т–Є–і–Є»
when it was Cyrillic: the clipboard was told the wrong alphabet. Every
alphabet now pastes as it was copied.

## 0.2.5 — 4 September 2026

**A second place to ask for the newest version.** When the download page
cannot be reached, the program asks for the same file in this repository;
a network that swallows one name rarely swallows both. Until now such a
network made the check say it could not check, from the first version on.

**A date in the language of the window.** In the list of past sessions an
older day is written the way the window's language writes it, "Aug 27" in
English, rather than one habit's numbers over another language's titles.

## 0.2.4 — 3 September 2026

**The first question.** On the first run the program asks how you work —
code yourself, with agents, just starting — and shapes the window to the
answer: a quiet look with four icons for a programmer, the full set under
Glass for working with agents, every button and the guide across the window
for a start. Asked once, before the folder; the application menu asks again
on request. A preset over the same files, never a mode.

**Six looks for programmers.** Ink, Graphite, Midnight and Ember dark,
Daylight and Linen light: flat, thin icons, four buttons, each with its own
colours and its own edge for the dock, the file list on the right.

**What changed, once.** After an update a window lists every version and what
each one brought; a cross closes it, the version number in the application
menu opens it again. Never on a fresh install.

**The install line checks whose signature the file carries**, keeps the old
app in place until the new one is copied whole, and refuses a version name
that is not one. A folder cannot run a program by being looked at. A page
block draws only web pages. A pressed update button goes away; a menu of the
agent bar closes when you press elsewhere; the update line opens its own
block beside a busy one.

## 0.2.3 — 3 September 2026

**An installer package.** Beside the disk image there is a `.pkg`: a copy
sent through a messenger opens from it, where the image alone was refused by
macOS. The release asks the messenger's question itself, so a build that
would be refused never ships.

## 0.2.2 — 3 September 2026

**A setting survives an update.** Nothing had ever proved it: the code that
moves an old settings file onto new defaults was trusted by being read, and
reading it says nothing about the version after next. It is now held by a
check — a complete settings file goes through it and every key is compared, and
only what a version's own note names may differ. A file already at the current
version is not rewritten at all.

**Dictation says which language it is hearing.** Two letters on the strip while
the microphone is open — `RU`, `EN` — taken from what the recogniser was
actually asked for. Dictating in a language other than the one you read stays
possible; it is no longer invisible.

**The monitor's address panel names the address the internet sees**, with the
one this machine has on its own network below it, and a copy button on each. It
is asked for at most once in ten minutes, only while the panel is on screen,
and the request carries nothing about the machine.

**And a release nobody was ever offered.** 0.2.1 was built, signed and
downloadable while the file every running copy reads to learn about new
versions still named 0.2.0. The download page and that file are now written by
the same script from the image that is actually there, and a disagreement
between them fails a check.

## 0.2.1 — 3 September 2026

**Read once more as an attacker would**, the morning after the fault receiver
went up. Four things closed before it went anywhere: a version string that
could break the counts inside a report and quietly reopen a closed issue; a
daily budget counted against an identifier the sender chooses for itself; a
receiver address that reached `curl` as an argument, where a leading dash is a
flag and the address can arrive from a settings archive somebody was sent; and
the install line — which works precisely because `curl` leaves no sandbox mark
— being the one road on which no signature was ever checked.

## 0.2.0 — 2 September 2026

**The night nobody is there for.** The machine is held awake while there is
work to do. An agent stopped by a usage limit goes back to work by itself when
the limit lifts — with a switch, and a badge in the morning that says what
happened. Sleep is released the moment the work ends.

**One line that installs and updates**, and a first run that survives whatever
road the file took to the machine.

**Everything a full reading of the program found.** The whole thing was read
end to end and the findings became work: a window that keeps drawing when a
panel throws, a session that arrived from another machine, a menu item that
reaches the window in front rather than whichever answered first, a file
dropped on the window landing where it was dropped, and eight smaller defects
that had been looked for rather than hit.

**A copy of the settings in iCloud Drive** as the default — a copy of the
archive, refreshed when the settings change, not the folder moved with a link
left behind.

## 0.1.2 — 2 September 2026

**The settings folder as one file, and back.** Save everything you have made —
themes, looks, skins, buttons, keys, agents — as a single archive, and restore
it on another Mac. The restore sets the old folder aside rather than deleting
it, and says so before it starts.

## 0.1.1 — 2 September 2026

**Signed by Apple and notarised.** The same program under a number of its own:
a Mac that has never seen it opens it without a word — no "cannot be verified",
no trip through System Settings.

The bump also found a defect in the download page itself, which had promised to
relink a release that was replaced and never did.

## 0.1.0 — 2 September 2026

**The first build handed out.** Six days from the first window to a program
somebody else could install, and by then it had: blocks that split, drag
between tabs and keep their shells; the agent control bar with sessions, skills
models and access read from the agent itself; the system monitor with skins;
a file open beside the shell with colouring for 227 kinds; dictation and reading
aloud through the system's own speech; the command line that drives every part
of the program; settings as a screen and as files; workspaces; the quake window;
and 40 languages with a guide in each.

---

<sub>Dates are the day the build was made. Everything before 0.1.0 was the six
days of building it, and is not a version anybody could install.</sub>
