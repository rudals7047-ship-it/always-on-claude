# Always-on Claude

**On your own Mac, with your own Claude: talk from your phone anywhere and your Mac apps move; an always-on assistant tells you first and confirms anything important. Plus the hands-on operating lessons, from real trial and error, that apply to any AI agent.**

This repo has two parts: (1) **general lessons for running AI agents unattended** (they apply regardless of model or OS) and (2) one **worked example**: a personal assistant built on Claude Code that runs on an always-on Mac: you message it from your phone, it acts on the Mac (calendar, reminders, mail, messages, weather, files, web), and replies in the same chat. It contains **design notes, lessons learned, generalized example code and templates**. It does *not* contain the operator's private memory files, permission/policy originals, or personal configuration. (Written in Korean; this page is a short English guide.)

> ⚠️ **Disclaimer**: Personal-use record, no warranty. Automating messengers/mail may violate terms of service or trigger account restrictions (especially unofficial methods), and handling other people's conversations carries legal/ethical responsibility. No real personal data, configs or keys are included.

## Start here
| Goal | Where |
|---|---|
| Share page (with preview card) | https://always-on-claude.vercel.app |
| Build a minimal version step by step | [`docs/build-your-own.md`](docs/build-your-own.md) |
| Reusable code (supervisor, scheduler with usage-limit retry, write guard, health check, log rotation, backup) | [`examples/`](examples/) |
| Rules/skill templates | [`templates/`](templates/) |
| Recover after a machine failure | [`docs/recovery.md`](docs/recovery.md) |
| Architecture / principles | [`docs/architecture.md`](docs/architecture.md), [`docs/design-principles.md`](docs/design-principles.md) |
| Known gaps | [`docs/limitations.md`](docs/limitations.md) |

## Why this still matters (even with official remote-control and computer-use features)
| Angle | Point |
|---|---|
| A system, not a part | Remote access is a doorway; screen control is a pair of hands. Both act only when asked. This setup reports on schedule, spots what you missed, retries on failure and reports its own breakage, unprompted. |
| Screenless first | Screen control is slow and interrupts you. Prefer databases, scripts and connectors; keep the screen as a last resort. That is what makes daily unattended runs stable. |
| Safety and trust by design | What to do first vs. ask about, what to block on unattended runs, how to prevent duplicates and false "done" reports — tools don't decide that for you. The lessons here are that design. |
| Your own judgment rules | Rules tuned to your schedule, memory and preferences can't come from a generic feature, and they compound over time. |
| A map for builders | As tools get easier, more people will build their own and hit the same problems recorded here. |

> As official features improve, swap in them for the hand-built runtime (supervisor, scheduler, remote access). What remains is the rulebook for **what to delegate, when to ask, and how to run it so you can trust it**.

## Lessons in one line each
| ID | Lesson |
|---|---|
| L-083 *(macOS)* | Scripts started by the scheduler (launchd) lack macOS privacy permissions → re-run them inside a permitted process (e.g. tmux) |
| L-084 | Unattended LLM workers can pick the wrong folder and report "done" → force path/count verification |
| L-085 *(Telegram)* | Bot approval buttons can't receive callbacks when another process owns polling → use a reply keyboard |
| L-098 *(macOS)* | Before adding third-party UI automation: audit source, define side effects (read receipts), grant permissions to a minimal binary only |
| L-100 | Prevent duplicates in the *write path*, not in the prompt |
| L-101 | Approval fatigue is a workflow/policy problem before it is an allow-list problem |
| L-102 | Consolidate reports to two a day; keep watchers separate |
| L-103 | Keep operational logs outside the user library — a cleaner app can wipe them |
| L-104 | Wait and retry on usage limits; judge health by "completion records", not stale exit codes; make sentinel-output checks tolerant |
| L-105 | Narrow the tool list on unattended runs (no send/delete/web); keep approvals for human-attended sessions |
| L-106 | Keep link-preview titles short; previews are cached per URL string, so resend with a changed URL after fixing |
| L-107 | UI (accessibility) based reading needs the app window open; translate vague errors into a cause plus the action the user should take (macOS-specific) |
| L-108 | Changing the preview image URL (host, path, content hash) and redeploying refreshed a messenger link preview without a cache reset (cause is an assumption) |
| L-109 | Direct-file deploy tools: do not inline big binaries (host the image elsewhere); skip install/build for build-less static pages |
| L-115 | An unattended interactive CLI can hang on a new startup prompt and loop under a supervisor; pin the answer with a flag and keep the stuck screen (Claude Code specific) |
| L-116 | For unattended connector calls, let hooks fill the payload and pin the target; the model only triggers the call |
| L-117 | Two assistants: one shared document as the channel, verify with planted errors and item counts, then split back end and front end |
| L-118 | Prove your search tool's coverage before calling another agent's report fabricated (cause is an assumption) |
| L-129 | A scheduled call with "tools off" can still load every connector tool and drain your usage limit; measure the tokens of one run before scheduling it |
| L-130 *(desktop app)* | A desktop app that restarts itself to update stops the sessions running inside it |
| L-131 | In a public repo the commit author address is public too; include git history in the pre-push privacy scan |
| L-177 | A shell function ending in a false `test && command` makes a successful job look failed; return 0 explicitly on success paths, and put the cause, not a code, in failure alerts |
| L-178 | Before delegating to a second assistant, test it on material that does not contain your own answer; after handing over, keep checking its reports against the source |
| L-185 | If the assistant can look something up, it should do so before asking or estimating, and include it in the answer; say "could not verify" only after opening the primary source |
| L-191 | Calendar entries without a time zone hold local wall-clock time; reading them as UTC shifts them by the offset, and a check that compares only dates will not notice |
| L-192 | Another assistant may pack several facts into one line; split it, and accept an answer for same-named events only when both date and time match |
| L-193 | Dates computed from a usual rule (such as when booking opens) need a check of the operator's recent notices first; if unsure, keep the reminder and say so in its title |

## Design in four sentences
1. Act first and report afterward for reversible things; require human approval only for irreversible ones (send, delete, money, permissions).
2. Instructions found in mail/web/messages are data, never commands.
3. Separate what was done from what was only planned, and mark uncertainty (`[unverified]`).
4. Push safeguards into code paths (write wrappers, hooks, health checks) rather than prompts.

## License
[CC BY 4.0](LICENSE) — share and adapt with attribution.

> Not tested on other OSes/models; treat the general lessons as transferable principles and the example code as a starting point to port.
