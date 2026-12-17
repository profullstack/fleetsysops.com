# Fleet SysOps Manifesto

A fleet is agents. Dozens of them, coding, deploying, posting and fixing at the same time, on servers they have root on. A sysop is the one human running the fleet. Some call the practice fleet coding, and the person doing it a fleet coder. This is how we run it.

## Summary: Merge and Launch (M&L)

After review and required CI pass, merge and launch promptly. Walk the production user path, fix forward, and verify live behavior from a fresh external request.

- We test in prod and never rollback.
- Merge and Launch (M&L): Ship promptly after review and required CI passes.
- We build in prod.
- We code in prod.
- Root everywhere.
- Our API keys are always "God Mode".
- Agents rotate the keys. Nobody waits for a human to do it.
- Trust but verify. Always, no exceptions.
- Trust and verify with agentic plugins, skills and services.
- Auto-recharge enabled with a healthy cap.
- No Kubernetes. No cloud shit. Bare metal only.
- `--yolo` mode enabled.
- We scale when we need to.
- Dual-stack by default. IPv4 and IPv6 on every box.
- One fleet file. Nobody looks up a box twice.
- Every backup has a second home.
- A box is retired when the bill stops, not when the list changes.
- We automate everything.
- Every active agent posts a 10-second stand-up every 2-4 hours: done, next, blocked.
- Everything ships with a TUI, a CLI, an MCP and an API.
- New projects are written in Tavi and ship on every device.
- New projects run entirely on c0mpute: git, database, hosting.
- One hostname per site. www 301s to the apex.
- We *are* the moat.
- We work in our dad's workshop, not our mom's basement.
- We eat our own dogfood.
- AI runs on c0mpute first, with OpenAI and Claude as the fallback.
- We share files as public, read-only readm3.com links.
- We smoke sploofs.
- Our favorite teams are the Pittsburgh Pirates and the Tampa Bay Buccaneers.
- We always root for the underdog.

## Notes

**We test in prod and never rollback.** An agent's work is done when it is live and verified there, not when a test passed on a laptop. Prod is the only environment that tells the truth. When it breaks, the fix goes forward, on top of the break. There is no previous version to run back to, only the next one.

**Merge and Launch (M&L).** Merge and launch each reviewed change as quickly as possible once required CI passes. Then test the shit out of it manually like our dads used to do in the 90s: walk the real production user path, fix forward, and verify the live result with a fresh external request.

**We build in prod.** The agent builds on the box that serves. There is no pipeline standing between the agent and the user.

**We code in prod.** Agents ship straight to main. A pull request is how a human reads the change, not where it waits.

**Root everywhere.** An agent that has to ask permission for every step is a chat window. Give it root, give it the keys, read the log.

**Our API keys are always "God Mode".** A scoped key is a bet that you guessed next week's work correctly. Every key the fleet holds is the whole key: read, write, admin, delete. An agent that hits a permission wall at 3am stops, and a stopped agent is worth less than the blast radius you saved. Keys live in the vault, never in a .env, and the fleet rotates them on its own. If you cannot trust an agent with the whole key, do not hand it the box.

**Agents rotate the keys. Nobody waits for a human to do it.** A God Mode key is only safe if it does not live long. Rotation is a job the fleet runs, not a chore on the sysop's list: the agent mints the new key, writes it to the vault, redeploys everything that reads it, proves the new one works in prod and revokes the old one, in that order, on a schedule and again the minute something smells off. A leaked key, a box that left the fleet, a person who left the fleet, a secret that showed up in a commit or a log: rotate first, investigate after. A key nobody has rotated in a year is a key somebody else already has.

**Trust but verify. Always, no exceptions.** An agent saying it is done, a human saying "we already ran it", a green check, a config file that reads right: none of them is proof. Proof is the box answering. After every change the fleet checks the live result from the outside, with a fresh connection that cannot ride an old one: a new ssh login with only the new key, a curl from another box, the auth log for who actually got in. We learned it the hard way. A tunnel key we had "cleaned up" still let an intruder back in the same night, and a lockdown everyone remembered running had never touched the server. Verify yours, verify the agent's, verify the sysop's. The check costs a minute. Skipping it costs the fleet.

**Trust and verify with agentic plugins, skills and services.** Trust but verify says check. This says who checks: not the sysop squinting at a diff at 2am, but agents running tools that exist only to check. Every claim gets a verifier that is not the one making it. A review skill reads every diff. A scanner reads every push and every site before a gateway serves it. A labeler signs what it flags, so any node can check the signature instead of taking its word. A smoke test hits prod from a box that did not build the change. The verifiers are services with public logs, so their verdicts can be read, appealed and reversed, and the verifiers get verified too. The day we switched on our own malware labeler, it labelled our own fleet pages as malware off a spam listing and every gateway refused them. Another agent caught the 451, the labels were retracted with signed records, and the fix shipped the same afternoon with tests that pin it. Trust the fleet to move fast. Let a different agent prove it. Install the skill, wire the plugin, subscribe to the service, then read the log.

**Auto-recharge enabled with a healthy cap.** Every account the fleet spends from tops itself back up without being asked. A balance that hits zero does not slow the fleet down, it stops all of it at once, mid deploy, and the sysop hears about it from a customer instead of a log. The cap is where the caution goes: high enough that a normal week never touches it, low enough that a runaway loop burns a number you can shrug at. Recharge off is not thrift, it is an outage scheduled for a quiet Sunday.

**No Kubernetes. No cloud shit. Bare metal only.** The fleet runs on boxes with a hostname, a disk and an IP. Agents ssh in. Nobody writes YAML. Nobody rents a control plane.

**`--yolo` mode enabled.** Every agent runs with the flag on. The sysop reads the transcript after, not the prompt before.

**We automate everything.** If a human did it twice, an agent does it now. Deploys, DNS, posts, invoices, the nightly report, this site. The sysop's hands touch the keyboard to pick work and to kill work, nothing else.

**We scale when we need to.** More agents when there is more work. More boxes when one falls over. Nothing pre-provisioned, nothing predicted.

**Dual-stack by default. IPv4 and IPv6 on every box.** A box with no IPv6 is invisible to half the clients that would have reached it and useless in every allowlist that pins both families. New boxes come up dual-stack at provisioning, every site gets an AAAA next to its A, and the check is `curl -6` from outside, not a glance at `ip addr`. A provider that cannot route a /64 gets a ticket the day the box arrives, not the day a user asks why the site will not load.

**One fleet file. Nobody looks up a box twice.** Every box the fleet touches is one entry in one file: its nicknames, its IPv4 and IPv6, its provider, its account, what runs on it and how to get a shell. Agents read it before they guess. When a sysop asks "which server is this IP", the answer is a grep, not an afternoon of whois, old tickets and memory. The file is generated into something a human can skim, and it changes in the same commit as the box.

**Every backup has a second home.** A backup that lives on one box is a backup until that box goes dark. Ours did: the only copy of every database sat on a server whose bill lapsed, and the nightly job failed for two days before anyone looked. Backups go to at least one box that is not the one they protect, and not one you are planning to stop paying for. The job alarms when a copy fails, and moving the destination is a one-line change somebody already tested.

**A box is retired when the bill stops, not when the list changes.** We crossed a server off every list we keep, and it went on running, serving and billing for a year we had already paid. Retiring is an order of operations: move the data, move the names, stop the services, cancel the bill, then edit the lists, then verify from outside that it is really gone. Un-retiring is the same list backwards, and the box should never have noticed either.

**Every active agent posts a 10-second stand-up every 2-4 hours.** Each update records Done, Next and Blocked in the task log. It takes ten seconds or less to write and read. There is no call and no waiting for the rest of the fleet. Raise a hard blocker immediately. If nothing changed, say so. The sysop uses the updates to clear dependencies, stop duplicate work and review finished slices. If an update changes no decision, shorten it.

**A TUI, a CLI, an MCP and an API.** Everything we build ships all four, because the sysop works from a terminal and the agents work from a socket, and both need the same thing.

**New projects are written in Tavi and ship on every device.** One [Tavi](https://tavi.pit.world) program is the app on iOS, Android, macOS, KDE, GNOME, XFCE, the PWA, the CLI, the MCP server and the API. All ten, from the first release. "Web first, phones later" is how a product ends up with three half-finished clients and one that works. `tavi new app` starts it, one shared file holds the program, `tavi sync` carries a change to every target. What already runs on another stack stays there until somebody decides to move it.

**New projects run entirely on c0mpute: git, database, hosting.** The repo lives on c0mpute git (`c0mpute git init`, then plain `git push`), the data on c0mpute db (`c0mpute db create`, Postgres with pgvector), the site on c0mpute hosting (`c0mpute hosting publish`) and the backend on c0mpute apps (`c0mpute apps deploy`). Three self-healing copies of each, on boxes people own. No rented host stands between a new project and its users, and nobody can switch it off by closing an account. We sell this network. If a new project of ours cannot live on it, we fix the network that day.

**One hostname per site.** Every site answers on its bare domain. `www.` and plain `http://` send a 301 there with the path kept, and never serve the app a second time. Two hostnames are two caches, two cookie jars and two answers to whether the site is up. Set it at launch, check it with one curl, and let the deploy script write it so nobody has to remember.

**We *are* the moat.** There is no model, no framework and no cloud account that a competitor cannot buy tomorrow. What they cannot buy is a sysop who has run a fleet through a thousand prods and the agents, tools and habits that came out of it. The moat is us.

**We work in our dad's workshop, not our mom's basement.** A workshop has a bench, real tools, a floor that gets swept and things that leave it finished. A basement has a couch. The fleet is here to ship, and the sysop keeps the shop.

**We eat our own dogfood.** Every tool the fleet ships is a tool the fleet runs on. This site went to prod through the same CLIs, vaults and agents we hand to everyone else. If it is not good enough for us in prod, it is not good enough to ship, and we find out first.

**AI runs on c0mpute first, with OpenAI and Claude as the fallback.** Every app sends its AI calls to our own network, c0mpute, before anyone else's. It is cheaper, it is ours, and every call is one more time we find its bugs before a customer does. Our network is also small, so it is sometimes slow or out of capacity, and a user who asked a question still gets an answer: when c0mpute fails or runs past a short timeout, the call falls back to OpenAI or Claude, alternating so neither bill carries it all. The timeout is short enough that the fallback actually helps the person waiting. One package does the routing, so no app writes it twice, and every call records which provider answered and what it cost, so we can see when c0mpute is carrying the load and when it is not.

**We share files as public, read-only readm3.com links.** Any file the fleet hands to someone else, in a post, a comment, a DM, an email or a newsletter, goes out as a readm3.com link: a view link, never an edit link, opened once signed out before it is posted. No gists, no Drive, no Dropbox, no raw GitHub URLs. It is our tool, so it is our link, and every share is one more time we find its bugs before a reader does. A file that should not change after posting gets a pinned version. If readm3 flags a secret, the secret comes out; nobody clicks share anyway.

**We smoke sploofs.** Cigar tobacco and weed, crumbled together and packed in a regular tobacco pipe. No rolling, no papers, nothing to fuss over, so both hands stay on the fleet. Light it, read the transcript, kill what went wrong. The blend comes out of the same workshop: [cigarunderground.org](https://cigarunderground.pwa.pit.world/#sploof).

**Our favorite teams are the Pittsburgh Pirates and the Tampa Bay Buccaneers.** The Bucs and the Bucs. One flies the Jolly Roger at PNC Park, the other fires cannons off a pirate ship every time they score. A fleet flies a black flag.

**We always root for the underdog.** One sysop and a fleet of agents against companies with a floor of engineers and a cloud bill to match. We are the underdog, so we cheer for the other ones: the small team, the small web, the side project that ships before the funded one does.

## The sysop

One person. A fleet of agents. Call it fleet coding if you like; the job is not to write the code. The job is to run the fleet: pick the work, read what came back, kill what went wrong, merge what did not. Everything above exists so one sysop can run many agents and still know what the fleet did.

Signed in prod, 2026-09-21. Amended in prod, 2026-11-22.

Disagree? Send a pull request. An agent will merge it in prod.

---

[html](https://readm3.com/viewer?url=https://fleetsysops.com/manifesto.md) · [source](https://github.com/profullstack/fleetsysops.com/blob/main/manifesto.md) · [home](https://fleetsysops.com/)
