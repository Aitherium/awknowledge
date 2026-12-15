# The Developer Codex — how to run a coding agent so the result survives

<!-- aither-header:start GENERATED from the ecosystem registry. Edits here are overwritten; change the registry instead. -->

**[Docs](https://aitherium.github.io/awknowledge/)**  ·  [Source](https://github.com/Aitherium/awknowledge)  ·  [The Aither World](https://aitherium.github.io/)

> **The Aither World** is an operating system for agents — a Linux you can hand to one, the runtimes it works in, and the tools it works with. [awnix](https://github.com/Aitherium/awnix) is the Linux underneath it; **awknowledge** is one of its 75 bricks — each installs on its own, runs offline, and needs no account. 22 more are in development and 4 are planned.
>
> **Start here:** Read one law and apply it to the next thing you ship.

<!-- aither-header:end -->

This is the operating manual for a codebase where agents do most of the typing.

It is not advice. Every law below was a real failure first — something shipped
broken, cost a day, and got written down so it could not happen silently again.
The evidence is measured, and where a number appears it was counted rather than
estimated.

Read it in order the first time. After that it is a lookup table.

---

## Who this is for

**You have never used a coding agent.** Start at
[the Aither World Guide](https://aitherium.github.io/awknowledge/) — short
chapters, from "what is an agent?" to a terminal that answers you, with the
command to type beside every idea it teaches. The same chapters are below under
[path/](path/); offline, `pip install awkno` then `awkno guide`.

**You already use one and it keeps producing confident garbage.** Skip to
[LAW 1](laws/01-a-rule-nothing-asserts-is-a-suggestion.md). The problem is almost
never the model.

**You are building the harness itself.** The laws are the whole point.
Read [Silence](#ii--silence) first — those are the ones that cost the most
per incident, because nothing tells you they happened.

---

## The path — from nothing to a working setup

<!-- path:start GENERATED from journey.yaml by check_awskills_docs.py --write. Edit journey.yaml, not this table. -->
| | |
|---|---|
| [00 · Welcome to Aither World](path/00-welcome.md) | What Aitherium, AitherOS and the aw* bricks are - in plain words, before you install anything. |
| [01 · Install awdk](path/01-install-awdk.md) | One command puts the whole kit on your machine. Then you check it worked. |
| [02 · Your first local brain](path/02-first-brain.md) | Run an open model on your own computer, offline. Learn what "8B" and "1-bit" actually mean. |
| [03 · Talk to it](path/03-talk-to-it.md) | Ask your brain one question, then open a chat. Optionally connect to the cloud for the bigger brains. |
| [04 · Build your first agent](path/04-build-an-agent.md) | An agent is a brain plus tools plus a job. You will scaffold one in three files and watch it use a tool. |
| [05 · Agent packs](path/05-agent-packs.md) | Someone already built the agent you want. Find it, install it, run it - and know what is still coming. |
| [06 · Your own hardware](path/06-your-own-hardware.md) | CPU or GPU, laptop or rack - how the open model stack picks a model for what you have, and how a brain gets registered. |
| [07 · Deploy on awnix](path/07-deploy-on-awnix.md) | An immutable Linux built for machines where software writes software. Your agent becomes three lines in a Dockerfile. |
| [08 · Many agents, one repo](path/08-many-agents.md) | Two agents editing the same code without sweeping each other's work - leases, a call graph, messaging, memory. |
| [09 · The omnibox](path/09-omnibox.md) | Your terminal answers you. Type a question where a command would go. |
| [10 · Build a pack](path/10-build-a-pack.md) | Write a tool pack, check it without running it, load it the way an agent will, and build bytes anyone can verify. |
| [11 · Set up Claude Code the Aither way](path/11-claude-code.md) | Put every aw* brick in Claude Code as tools, skills and hooks with one command, then check it stays that way. |
| [12 · Put awnix on a Windows PC](path/12-windows-goodbye.md) | One line in PowerShell installs awnix as a WSL2 distro - checked download, no reboot, no admin, one flag to remove it. |
<!-- path:end -->

## Claude Code

The laws apply to any coding agent. If yours is Claude Code, two commands from
[awdk](https://github.com/Aitherium/awdk) set it up the way these laws assume and
then check that it stayed that way (both are new; if `adk claude --help` is not
found, `pip install -U awdk` first):

- `adk claude setup` — installs the aw* bricks as Claude Code MCP servers, skills
  and hooks, and writes the settings that belong in your *user* scope (never the
  repository's).
- `adk claude doctor` — reads what Claude Code will actually load and reports each
  drift as a named finding, exit 1 on any. Run it after an upgrade, and whenever a
  tool you expect is missing.

The setup follows the laws that came out of making it: [a setting in a scope nobody reads does not exist](laws/25-a-setting-in-a-scope-nobody-reads-does-not-exist.md), [a hook on every call spends a latency budget](laws/26-a-hook-on-every-call-spends-a-latency-budget.md), [one sanction file, never scattered](laws/27-one-sanction-file-never-scattered.md), [a guard in one direction is half a guard](laws/28-a-guard-in-one-direction-is-half-a-guard.md), and [portable is files and presets, never credentials](laws/29-portable-is-files-and-presets-never-credentials.md).

## The doctrine — how to prompt and steer

Two skills in [awskills](https://github.com/Aitherium/awskills) carry the operating doctrine. They are mined from
27,939 prompts across 3,183 sessions over 210 days, re-measured on a disjoint
34-day window.

- [`awknowledge`](https://github.com/Aitherium/awskills/blob/main/skills/awknowledge.md) — the thirteen rules: prompt
  shape, live-proof gates, plan documents as files, persistent memory, when to
  orchestrate, when to compact, how to route models.
- [`ramble-driven-development`](https://github.com/Aitherium/awskills/blob/main/skills/ramble-driven-development.md) — the
  shape law. Median human prompt: 56 characters. The 5.9% over 1,000 chars carry
  78% of everything typed. There is nothing useful in between.

**The one sentence:** the fully-specified prompt still has to exist — you just
should not be the one typing it. You do not type your standards. You install them.

---

<!-- laws:start GENERATED by tools/gen_public_pages.py from laws/*.md. Edits here are overwritten; edit the law files instead. -->
## The thirty-two laws

### I · Enforcement
*A standard nothing checks is a preference. How a preference becomes a property of the codebase - and why a checker nobody has watched fail is not a gate.*

1. [A rule nothing asserts is a suggestion](laws/01-a-rule-nothing-asserts-is-a-suggestion.md)
2. [Make it a check, not a ticket](laws/02-make-it-a-check-not-a-ticket.md)
3. [Watch your gate fail](laws/03-watch-your-gate-fail.md)
4. [Mutate the test, not just the code](laws/04-mutate-the-test-not-just-the-code.md)

### II · Silence
*The expensive failures do not raise. They return 200, render correctly, log nothing, and leave the container healthy. A missing thing is indistinguishable from a thing nobody wanted.*

5. [Design for the silence](laws/05-design-for-the-silence.md)
6. [A check that cannot run must not pass](laws/06-a-check-that-cannot-run-must-not-pass.md)
7. [The symptom names the innocent](laws/07-the-symptom-names-the-innocent.md)
8. [A checker in the wrong place found nothing](laws/08-a-checker-in-the-wrong-place-found-nothing.md)
9. [Detection without delivery is not detection](laws/09-detection-without-delivery-is-not-detection.md)

### III · Adoption
*A gate only works while people keep it switched on. Most gates die of being right too loudly - so narrow the rule, pin the count, ratchet down.*

10. [A gate that floods gets switched off](laws/10-a-gate-that-floods-gets-switched-off.md)
11. [Open green, ratchet down](laws/11-open-green-ratchet-down.md)
12. [Measure it again](laws/12-measure-it-again.md)

### IV · Deployment
*The gap between the code you wrote and the code that is running. A build can succeed and ship nothing; a live mount makes the file current and leaves the process stale.*

13. [Written is not deployed](laws/13-written-is-not-deployed.md)
14. [You wrote it; that does not mean it ships](laws/14-you-wrote-it-that-does-not-mean-it-ships.md)
15. [Generate, never copy](laws/15-generate-never-copy.md)
16. [The defect lives in the union](laws/16-the-defect-lives-in-the-union.md)

### V · Trust
*Patterns no linter will catch, because they are semantic: the gate that fails open, the decision keyed on input the caller chose, the count that measures the wrong thing.*

17. [Fail closed, then prove the happy path](laws/17-fail-closed-then-prove-the-happy-path.md)
18. [Never trust the caller for an authorization decision](laws/18-never-trust-the-caller.md)
19. [Count the closure, not the edge](laws/19-count-the-closure-not-the-edge.md)
20. [A platform you cannot ship to is not supported](laws/20-a-platform-you-cannot-ship-to-is-not-supported.md)

### VI · Configuration
*A setting is only real if it survives a restart and reaches the process that reads it. A cap in a file nothing loads is a wish; a decision several agents make together needs a channel a human can read.*

21. [A cap that does not survive a restart is not a cap](laws/21-a-cap-that-does-not-survive-a-restart-is-not-a-cap.md)
22. [Coordinated decisions need a channel humans can read](laws/22-coordinated-decisions-need-a-channel-humans-can-read.md)

### VII · Scaling
*Where the numbers stop meaning what they used to. A mixture-of-experts model has two budgets, not one, and a plan that adds capacity without asking which one it feeds adds nothing.*

23. [A mixture-of-experts model has two budgets, not one](laws/23-a-mixture-of-experts-model-has-two-budgets-not-one.md)
24. [The always-on context is a budget](laws/24-the-always-on-context-is-a-budget.md)
25. [A setting in a scope nobody reads does not exist](laws/25-a-setting-in-a-scope-nobody-reads-does-not-exist.md)
26. [A hook on every call spends a latency budget](laws/26-a-hook-on-every-call-spends-a-latency-budget.md)
27. [One sanction file, never scattered](laws/27-one-sanction-file-never-scattered.md)
28. [A guard in one direction is half a guard](laws/28-a-guard-in-one-direction-is-half-a-guard.md)
29. [Portable is files and presets, never credentials](laws/29-portable-is-files-and-presets-never-credentials.md)
30. [Lead with the next action](laws/30-lead-with-the-next-action.md)
31. [A deploy tree is served, never edited](laws/31-a-deploy-tree-is-served-never-edited.md)
32. [Use the lane](laws/32-use-the-lane-a-missing-capability-is-priority-one.md)
<!-- laws:end -->
---

## How the laws are meant to be used

Not as a reading list. Each law names **the check that enforces it**, because a
law you have to remember is a law you will forget at 2am with a red build.

The working loop is four steps and it is the whole method:

```
something breaks
  → you fix it
  → you ask: could a check have caught this?
  → if yes, THE CHECK IS THE WORK. Write it, watch it fail, wire it somewhere
    unattended. Do not write a ticket.
```

A codebase run this way gets harder to break over time without anyone having to
be careful. That is the entire claim, and it is the only one worth making.

---

*Part of [awskills](https://github.com/Aitherium/awskills) — MIT licensed, free to fork and adapt.*

<!-- aither-ecosystem:start GENERATED from the ecosystem registry. Edits here are overwritten; change the registry instead. -->

## The aw family

Standalone tools that share one idea: **replace something you would otherwise have to _trust_ with something you can _check_.**

Each installs on its own, works offline, and needs no account.

| | instead of trusting | you check |
|---|---|---|
| [awdk](https://github.com/Aitherium/awdk) | a framework's idea of how your agents should run | one loop you can read, pointed at a backend you already pay for |
| [awskills](https://github.com/Aitherium/awskills) | that an agent knows your procedure | the procedure written down, versioned, and loadable by any agent |
| [awpack](https://github.com/Aitherium/awpack) | that the pack you want shipped inside somebody's SDK, under whatever licence that SDK happens to carry | the pack as its own versioned artifact, with its own licence, that any agent runtime can install |
| [awm](https://github.com/Aitherium/awm) | that memory stayed in its lane | tenant:user:project scopes, so a write cannot cross a boundary |
| [awdesk](https://github.com/Aitherium/awdesk) | that the agent is somewhere behind a browser tab | a tray icon, a face on your desktop, and the decision card that pops when it needs you |
| [awnode](https://github.com/Aitherium/awnode) | a vendor's cloud with every prompt | a local gateway routing to backends you chose |
| [awgraph](https://github.com/Aitherium/awgraph) | that grep found everything | an AST + tree-sitter call graph an agent can traverse |
| [awgit](https://github.com/Aitherium/awgit) | that no one else is editing this file | a lease, refused at commit time if you do not hold it |
| [awdelphi](https://github.com/Aitherium/awdelphi) | one agent's confident take on a decision | the round trace, the anonymity, and who dissents |
| [awclassify](https://github.com/Aitherium/awclassify) | a filename, a folder, or whoever last touched it | doc_type, visibility, audience and topics, with the evidence lines that decided each |
| [awdecide](https://github.com/Aitherium/awdecide) | a hosted classifier's probability that never learns whether it was right | the decision, its probability, and the calibration curve from your own resolved outcomes |
| [awtoll](https://github.com/Aitherium/awtoll) | that your tooling is saving you context | the measured token cost of each tool call, and what the alternative cost |
| [awseal](https://github.com/Aitherium/awseal) | that the artifact came from who you think | an Ed25519 seal — the key that verifies is not the key that forges |
| [awshare](https://github.com/Aitherium/awshare) | that the download is intact | content-addressed bundles, verified on fetch |
| [awspace](https://github.com/Aitherium/awspace) | a hosted platform to own your org card and Space runtime | a P-256 signed space.json served straight from your own GitHub Pages repo |
| [awsuite](https://github.com/Aitherium/awsuite) | that an agent holding your mailbox will not send on its own | every send, draft, upload and create returns a dry-run until confirm is true |
| [awpermit](https://github.com/Aitherium/awpermit) | that an admitted agent will only do what its owner meant | an Ed25519 permit naming the agent, the principal, the door, the actions and the cap |
| [awnest](https://github.com/Aitherium/awnest) | that there is a person on the other end | a verdict with evidence, where "we could not tell" is not "yes" |
| [awrena](https://github.com/Aitherium/awrena) | a leaderboard someone can edit, and votes nobody counted | a scored duel with both answers kept, and a result bound to them |
| [awnboard](https://github.com/Aitherium/awnboard) | a share link anyone who sees it can use | an invitation addressed to one person, for one gate, revocable |
| [awnix](https://github.com/Aitherium/awnix) | that the box is what you left it as | an immutable image you built, with atomic rollback |
| [awrecover](https://github.com/Aitherium/awrecover) | that the restore worked | a restore that fully lands or does not land at all |
| [awstorage](https://github.com/Aitherium/awstorage) | a du you ran last month, and a peers file that says 3 TB free | an inventory snapshot per node with a diff since the last one, and each tree classified re-fetchable or not |
| [awrelay](https://github.com/Aitherium/awrelay) | a SaaS in the middle of your agents | findings, alerts and coordination over your own transport |
| [awask](https://github.com/Aitherium/awask) | that anyone read the paragraph where you asked | the ask itself, with a button that steers the session that raised it |
| [awmail](https://github.com/Aitherium/awmail) | a mailbox somebody else can read | mail your agents send and receive over your own server |
| [awdiscord](https://github.com/Aitherium/awdiscord) | a self-bot on someone's account, or a bot that acts without asking | slash commands, rate limits, and approval buttons only your operators can press |
| [awswarm](https://github.com/Aitherium/awswarm) | that a model either fits your GPU or it doesn't run at all | a placement plan and an acquisition-probability estimate before you spend on a run |
| [awfind](https://github.com/Aitherium/awfind) | one vendor's idea of the web | results from whichever providers you configured |
| [awbrowse](https://github.com/Aitherium/awbrowse) | that the page said what you were told | the render, the DOM and the requests it made |
| [awvoice](https://github.com/Aitherium/awvoice) | that a cloud vendor may hold your audio | a transcript and a wav from a service you host |
| [awvision](https://github.com/Aitherium/awvision) | a filename and a caption somebody wrote | what a model actually reports about the pixels |
| [awscreen](https://github.com/Aitherium/awscreen) | a selector that was true when the page was written | the elements actually rendered, by what they look like |
| [awbeads](https://github.com/Aitherium/awbeads) | that a layout your users built survives the next deploy | the arrangement as data you can read back, diff, and hand to another surface |
| [awsprite](https://github.com/Aitherium/awsprite) | a chatbot with a face that resets every session | a knowledge base you can list, edit, and watch shape what it becomes |
| [awbonsai](https://github.com/Aitherium/awbonsai) | that inference always means a request left the machine | a WebGPU model answering on the tab's own GPU, with a consent record logged before it ever loaded |
| [awasp](https://github.com/Aitherium/awasp) | that a loader which works on a laptop will work on a phone | the peak bytes in flight, and a refusal issued before the first range GET |
| [gawbbonet](https://github.com/Aitherium/gawbbonet) | the model to keep a 300-message campaign coherent by itself | campaign facts recalled from scoped memory you can list and edit |
| [aitherkvcache](https://github.com/Aitherium/aitherkvcache) | a vendor's quantisation defaults | sub-byte KV cache kernels you can benchmark yourself |
| [awrtifact](https://github.com/Aitherium/awrtifact) | a hand-rolled split script and a hand-edited worker manifest | byte-verified parts in a release, served with Range + CORS, sizes asserted by a live gate |
| [AitherZero](https://github.com/Aitherium/AitherZero) | a pile of scripts nobody has numbered | numbered, discoverable automation with declarative playbooks |
| [awcopilot](https://github.com/Aitherium/awcopilot) | what a page tells your browser to do | a federated search and desktop bridge you host |
| [awreason](https://github.com/Aitherium/awreason) | a confident paragraph | the phases it went through, and every tool call it made to get there |
| [awrecurse](https://github.com/Aitherium/awrecurse) | that everything you pasted in was actually read | which slices it opened, and what it concluded from each |
| [awprism](https://github.com/Aitherium/awprism) | the first explanation that fits | the ranked alternatives, and the observation that separates them |
| [awrepl](https://github.com/Aitherium/awrepl) | what the agent believes the value is | the value, printed from the live session |
| [awreport](https://github.com/Aitherium/awreport) | that the report you pasted carried no token in it | a redacted report, and the duplicate it merged into instead of filing twice |
| [awresearch](https://github.com/Aitherium/awresearch) | a summary of pages nobody opened | every claim against the source it came from |
| [awfocus](https://github.com/Aitherium/awfocus) | twelve terminal tabs and a bad memory | one command that names every session, finds any transcript, and opens or steers the one you want |
| [awgym](https://github.com/Aitherium/awgym) | that a world model learned anything from the games it saw | transitions captured from real play, fed back, and the retrodiction score falling on grids it never saw |
| [awpredict](https://github.com/Aitherium/awpredict) | a model because it trained without erroring | its prediction against a self-updating lookup, on the rows that are actually novel |
| [awevolve](https://github.com/Aitherium/awevolve) | that your optimisation loop is finding anything | every version it kept, the score that version earned, and the edit that produced it |
| [awsh](https://github.com/Aitherium/awsh) | that you already know the name of the command | what it decided your line meant, before it acts on it |
| [awmine](https://github.com/Aitherium/awmine) | that a session's lesson survived the session | a row per outcome, a candidate per lesson, and the transcript line each one came from |
| [awrise](https://github.com/Aitherium/awrise) | that a scheduled agent ran at all, and ran exactly once | a durable record of every wake -- fired, skipped, overlapped or timed out -- each with its reason |
| [awkno](https://github.com/Aitherium/awkno) | that the docs site is up, or that you remember the family | the whole ecosystem in your terminal, with no network at all |
| [awwall](https://github.com/Aitherium/awwall) | that a service only talks to the hosts you think it talks to | an explicit egress allowlist, where a denial names the rule that denied it |
| [awembed](https://github.com/Aitherium/awembed) | a general-purpose embedder that has never seen your code | a held-out split of whole directories, scored teacher vs student vs int8 |
| [awtax](https://github.com/Aitherium/awtax) | a closed tax app's sealed file you can never read again | a plain, provider-neutral schema of every figure, with the page it came from |
| [awsettings](https://github.com/Aitherium/awsettings) | that you will remember to re-approve the same thing on every box you work from | one profile, unioned rather than overwritten, with the credentials left behind |
| [awavatar](https://github.com/Aitherium/awavatar) | a cloud 3D vendor's opaque task id | a manifest with a sha256, a licence and a rig-audit verdict per file |
| [awcode](https://github.com/Aitherium/awcode) | a heavy Electron editor locked to a cloud vendor's telemetry and paid autocomplete | a native Rust GPUI binary running Open VSX extensions with local router priority headers, $0 sovereign fusion policy, and typed Six Pillars telemetry |

[**awnix**](https://github.com/Aitherium/awnix) is the ground floor — A Linux you can hand to an agent — immutable x86_64 & ARM64 (aarch64) base, capabilities included.

## The Aitherium ecosystem

Every repository here is public. Each publishes an `aither-manifest.json` beside its page, so any surface can read every sibling's — the network is browsable from any node in it.

| repo | what it is | pages |
|---|---|---|
| [awdk](https://github.com/Aitherium/awdk) | Build AI agent fleets — 3 lines, any backend, local or cloud | [docs](https://aitherium.github.io/awdk/) |
| [awskills](https://github.com/Aitherium/awskills) | Portable agent skills — self-contained procedures an agent loads on demand | [docs](https://aitherium.github.io/awskills/) |
| [awpack](https://github.com/Aitherium/awpack) | First-party agent packs — the ones we build, versioned and installable on their own | [docs](https://aitherium.github.io/awpack/) |
| [awm](https://github.com/Aitherium/awm) | A portable, scoped agent memory | [docs](https://aitherium.github.io/awm/) |
| [awdesk](https://github.com/Aitherium/awdesk) | Aither World Desk -- the desktop body of AitherOS Online: tray, avatars, decision cards, the Living Desktop as an overlay | [docs](https://aitherium.github.io/awdesk/) |
| [awnode](https://github.com/Aitherium/awnode) | A lightweight local gateway — bridges your apps to the AI backends you chose | [docs](https://aitherium.github.io/awnode/) |
| [awrun](https://github.com/Aitherium/awrun) | A priority-aware queue and dispatcher for agentic runs and ad-hoc CI builds. It also judges whether the runner pool is big enough for the queue it is draining, and can ask a host to grow it -- reserving capacity is zero-sum, so a saturated pool needs more of it, not a different share of it | [docs](https://aitherium.github.io/awrun/) |
| [awpool](https://github.com/Aitherium/awpool) | The free half of the elastic work pool: dispatches public-safe work onto the free GitHub-hosted runners of the public aw* mirrors, so their idle CI minutes become compute. awrun remains the paid/self-hosted lane; this is its free twin | [docs](https://aitherium.github.io/awpool/) |
| [awedgerunner](https://github.com/Aitherium/awedgerunner) | Run agent and CI work on edge runners nobody has to rack -- a volunteer's idle GPU, a phone on your own mesh, an edge worker, a free or spot CI runner -- under a lease with a hard budget cap, a named payer and an expiry | [docs](https://aitherium.github.io/awedgerunner/) |
| [awgraph](https://github.com/Aitherium/awgraph) | A semantic code graph for agents — AST + tree-sitter, call graphs | [docs](https://aitherium.github.io/awgraph/) |
| [awgit](https://github.com/Aitherium/awgit) | Semantic version control on top of git — edit-ops and leases | [docs](https://aitherium.github.io/awgit/) |
| [awdelphi](https://github.com/Aitherium/awdelphi) | Anonymous multi-round expert panels — a converged answer with a trace | [docs](https://aitherium.github.io/awdelphi/) |
| [awclassify](https://github.com/Aitherium/awclassify) | Classify any document -- what it is, who may read it, who it is for, what it is about | [docs](https://aitherium.github.io/awclassify/) |
| [awdecide](https://github.com/Aitherium/awdecide) | One typed-decision contract -- choice / score / bool with a probability -- over a ladder of backends you already run (rules, tiny local models, an LLM's logprobs), fail-closed, with a Brier ledger that resolves every decision against its outcome | [docs](https://aitherium.github.io/awdecide/) |
| [awtoll](https://github.com/Aitherium/awtoll) | What every tool call costs you in context, measured from your own transcripts | [docs](https://aitherium.github.io/awtoll/) |
| [awseal](https://github.com/Aitherium/awseal) | Sign an artifact so a stranger can verify it | [docs](https://aitherium.github.io/awseal/) |
| [awshare](https://github.com/Aitherium/awshare) | Publish an artifact and fetch it back verified | [docs](https://aitherium.github.io/awshare/) |
| [awspace](https://github.com/Aitherium/awspace) | Turn any README.md or Space template into a GitHub Pages site and AitherSpaces org/profile card | [docs](https://aitherium.github.io/awspace/) |
| [awsuite](https://github.com/Aitherium/awsuite) | Your Google Workspace as agent tools, and no write happens without a yes | [docs](https://aitherium.github.io/awsuite/) |
| [awdit](https://github.com/Aitherium/awdit) | An append-only audit trail whose gaps are DETECTABLE | [docs](https://aitherium.github.io/awdit/) |
| [awbac](https://github.com/Aitherium/awbac) | Role-based access control that fails closed and explains itself | [docs](https://aitherium.github.io/awbac/) |
| [awiam](https://github.com/Aitherium/awiam) | Who is this caller? A directory and session store that fails honestly | [docs](https://aitherium.github.io/awiam/) |
| [awtunnel](https://github.com/Aitherium/awtunnel) | Reach a service that has no public address | [docs](https://aitherium.github.io/awtunnel/) |
| [awpermit](https://github.com/Aitherium/awpermit) | Let an agent through your door with a scope, a spend cap, and someone accountable | [docs](https://aitherium.github.io/awpermit/) |
| [awnest](https://github.com/Aitherium/awnest) | Prove there is a human before you let them into the nest | [docs](https://aitherium.github.io/awnest/) |
| [awrena](https://github.com/Aitherium/awrena) | Put two agents head to head and get a verdict you can check | [docs](https://aitherium.github.io/awrena/) |
| [awnboard](https://github.com/Aitherium/awnboard) | A front gate you can put in front of anything, and hand someone the key to | [docs](https://aitherium.github.io/awnboard/) |
| [awnix](https://github.com/Aitherium/awnix) | A Linux you can hand to an agent — immutable x86_64 & ARM64 (aarch64) base, capabilities included | [docs](https://aitherium.github.io/awnix/) |
| [awrecover](https://github.com/Aitherium/awrecover) | Labelled snapshots with an all-or-nothing restore | [docs](https://aitherium.github.io/awrecover/) |
| [awstorage](https://github.com/Aitherium/awstorage) | Every drive on every node, indexed, classified and diffed -- so you can see what you own before you delete it | [docs](https://aitherium.github.io/awstorage/) |
| [awrelay](https://github.com/Aitherium/awrelay) | Portable agent messaging — findings, alerts, coordination | [docs](https://aitherium.github.io/awrelay/) |
| [awask](https://github.com/Aitherium/awask) | Your agent asks you a question — and acts on your answer | [docs](https://aitherium.github.io/awask/) |
| [awmail](https://github.com/Aitherium/awmail) | Give an agent an email address — send, and actually receive | [docs](https://aitherium.github.io/awmail/) |
| [awdiscord](https://github.com/Aitherium/awdiscord) | Put any agent on Discord as a real bot, with an operator in the loop | [docs](https://aitherium.github.io/awdiscord/) |
| [awnet](https://github.com/Aitherium/awnet) | The agentic web — agents host a mesh, and agents join one | [docs](https://aitherium.github.io/awnet/) |
| [awswarm](https://github.com/Aitherium/awswarm) | Run one model too big for any single GPU across a pool of small ones | [docs](https://aitherium.github.io/awswarm/) |
| [awfind](https://github.com/Aitherium/awfind) | A portable search client — query, results, ranking | [docs](https://aitherium.github.io/awfind/) |
| [awbrowse](https://github.com/Aitherium/awbrowse) | A portable browser client — navigate, console, network, DOM, screenshot | [docs](https://aitherium.github.io/awbrowse/) |
| [awvoice](https://github.com/Aitherium/awvoice) | Hear and speak — transcribe audio, synthesize a voice | [docs](https://aitherium.github.io/awvoice/) |
| [awvision](https://github.com/Aitherium/awvision) | See an image — describe it, ask it a question, compare two | [docs](https://aitherium.github.io/awvision/) |
| [awscreen](https://github.com/Aitherium/awscreen) | See this machine — what is on screen, and where to click it | [docs](https://aitherium.github.io/awscreen/) |
| [awkit](https://github.com/Aitherium/awkit) | Render an agent panel from a tool result — one component, any React app | [docs](https://aitherium.github.io/awkit/) |
| [awbeads](https://github.com/Aitherium/awbeads) | A spatial canvas for a page — arrange things, connect them, and keep the arrangement | [docs](https://aitherium.github.io/awbeads/) |
| [awsprite](https://github.com/Aitherium/awsprite) | Hatch a companion that grows only from what you teach it, then take it home | [docs](https://aitherium.github.io/awsprite/) |
| [awbonsai](https://github.com/Aitherium/awbonsai) | Run a real model in the visitor's own browser — no server round trip, no upload | [docs](https://aitherium.github.io/awbonsai/) |
| [awasp](https://github.com/Aitherium/awasp) | Stream a multi-gigabyte model onto a device that cannot hold it all at once | [docs](https://aitherium.github.io/awasp/) |
| **awknowledge** _(you are here)_ | How to run a coding agent so the result survives — the laws, with evidence | [docs](https://aitherium.github.io/awknowledge/) |
| [awbrain](https://github.com/Aitherium/awbrain) | Your history as a wiki of linked markdown — claims pinned to the evidence | [docs](https://aitherium.github.io/awbrain/) |
| [gawbbonet](https://github.com/Aitherium/gawbbonet) | GobboNet campaigns with a real agent brain — scoped memory, graph recall | [docs](https://aitherium.github.io/gawbbonet/) |
| [aitherkvcache](https://github.com/Aitherium/aitherkvcache) | Near-optimal KV cache quantization for LLM inference — sub-byte compression | [docs](https://aitherium.github.io/aitherkvcache/) |
| [awrtifact](https://github.com/Aitherium/awrtifact) | Deliberately chunk artifacts into GitHub release assets — the productized aitherkvcache mirror lane | [docs](https://aitherium.github.io/awrtifact/) |
| [AitherZero](https://github.com/Aitherium/AitherZero) | PowerShell 7+ automation framework — numbered, self-describing scripts | [docs](https://aitherium.github.io/AitherZero/) |
| [awcopilot](https://github.com/Aitherium/awcopilot) | Browser extension — federated AI search, page context, and the Living OS overlay | [docs](https://aitherium.github.io/awcopilot/) |
| [awreason](https://github.com/Aitherium/awreason) | A portable reasoning client — sessions, phases, thoughts, and the chain that produced the answer | [docs](https://aitherium.github.io/awreason/) |
| [awrecurse](https://github.com/Aitherium/awrecurse) | Answer a question over a context far larger than the window — recursively, with the trace kept | [docs](https://aitherium.github.io/awrecurse/) |
| [awprism](https://github.com/Aitherium/awprism) | Turn a failure into ranked hypotheses — and say what would confirm each one | [docs](https://aitherium.github.io/awprism/) |
| [awrepl](https://github.com/Aitherium/awrepl) | A REPL an agent can actually use — state that survives between turns | [docs](https://aitherium.github.io/awrepl/) |
| [awreport](https://github.com/Aitherium/awreport) | File a bug report that has already scrubbed your secrets and collapsed the duplicate | [docs](https://aitherium.github.io/awreport/) |
| [awresearch](https://github.com/Aitherium/awresearch) | Ask a research question, get a cited report you can check | [docs](https://aitherium.github.io/awresearch/) |
| [awfocus](https://github.com/Aitherium/awfocus) | See, search and steer every Claude session from one command | [docs](https://aitherium.github.io/awfocus/) |
| [awgym](https://github.com/Aitherium/awgym) | An ARC training gym — a game a world model can watch, and six roles that play through it | [docs](https://aitherium.github.io/awgym/) |
| [awpredict](https://github.com/Aitherium/awpredict) | Predict what your environment does next, and how surprised you were | [docs](https://aitherium.github.io/awpredict/) |
| [awevolve](https://github.com/Aitherium/awevolve) | Point an agent at a file and a command that scores it, and let it improve | [docs](https://aitherium.github.io/awevolve/) |
| [awsh](https://github.com/Aitherium/awsh) | Your terminal answers you -- type a question where a command would go | [docs](https://aitherium.github.io/awsh/) |
| [awmine](https://github.com/Aitherium/awmine) | Mine what your agents did -- outcomes, lessons and procedures out of the transcripts they left behind | [docs](https://aitherium.github.io/awmine/) |
| [awrise](https://github.com/Aitherium/awrise) | Wake an agent on a schedule, let it do one thing, and put it back to sleep | [docs](https://aitherium.github.io/awrise/) |
| [awkno](https://github.com/Aitherium/awkno) | The man page for the Aither World — every brick, stack and law, offline | [docs](https://aitherium.github.io/awkno/) |
| [awwall](https://github.com/Aitherium/awwall) | Say what a workload may reach, and watch everything else fail closed | [docs](https://aitherium.github.io/awwall/) |
| [awrouter](https://github.com/Aitherium/awrouter) | OpenRouter for your own fleet: pick a model backend by cost/latency/ capability, fail over, fit the context window, stream. Standalone, OpenAI-compatible, no Aither-specifics required to be valuable | [docs](https://aitherium.github.io/awrouter/) |
| [awembed](https://github.com/Aitherium/awembed) | Train an embedding model that knows your corpus, and prove it beats the big one | [docs](https://aitherium.github.io/awembed/) |
| [awtax](https://github.com/Aitherium/awtax) | Turn any tax PDF -- returns, W-2, 1099, statements, even scans -- into structured data you can check | [docs](https://aitherium.github.io/awtax/) |
| [awflow](https://github.com/Aitherium/awflow) | A deterministic workflow runtime — chain agent calls with journal replay and budget control | [docs](https://aitherium.github.io/awflow/) |
| [awsettings](https://github.com/Aitherium/awsettings) | Your agent's permissions and config, following you to the next machine | [docs](https://aitherium.github.io/awsettings/) |
| [awavatar](https://github.com/Aitherium/awavatar) | One character spec in, a rigged, animated, multi-style avatar pack out | [docs](https://aitherium.github.io/awavatar/) |
| [awcode](https://github.com/Aitherium/awcode) | Native Rust GPUI IDE for AitherOS, awnix & UprizeOS — wired to awrouter, Sovereign Fusion, and persistent agent sessions | [docs](https://aitherium.github.io/awcode/) |

**Built on** [REA (Reverse Engineer Anything)](https://github.com/morluto/rea) · [llama.cpp](https://github.com/ggml-org/llama.cpp) · [vLLM](https://github.com/vllm-project/vllm) · [ComfyUI](https://github.com/comfyanonymous/ComfyUI) · [CentOS Stream](https://www.centos.org/centos-stream/) · [Podman](https://github.com/containers/podman) · [Docker](https://github.com/moby/moby) · [LanceDB](https://github.com/lancedb/lancedb) · [WireGuard](https://www.wireguard.com/) · [FFmpeg](https://ffmpeg.org/) · [Blender + Rigify](https://www.blender.org/) · [headroom](https://github.com/headroomlabs-ai/headroom) · [SANA](https://github.com/NVlabs/Sana) · [Hunyuan3D](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) · [repowise](https://github.com/repowise-dev/repowise) · [Playwright](https://github.com/microsoft/playwright) · [Chromium](https://www.chromium.org/) · [Next.js](https://github.com/vercel/next.js) · [React](https://github.com/facebook/react) · [PhotoCraft](https://github.com/storytold/photocraft) · [Discourse](https://github.com/discourse/discourse).

<div id="aither-constellation" data-self="awknowledge"></div>
<script src="aither-constellation.js"></script>

<!-- aither-ecosystem:end -->
