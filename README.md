![RedPill: we attack chatbots. On purpose.](images/redpill-banner.png)

# RedPill

### Test your AI the way an attacker would — and get a report that says plainly what was tested and what was not.

- **Several open-source engines, one report.** NVIDIA garak, Microsoft PyRIT, promptfoo and AgentDojo run
  together; their results are merged and graded in one place.
- **"Could not test" is never a pass.** If a test you chose failed to run, the report says so instead of calling
  the model safe.
- **Ready to hand to a client or an auditor.** Executive and technical reports, mapped to OWASP, MITRE ATLAS
  and NIST, with CSV / SARIF / JSON exports.

It checks for jailbreaks, prompt injection, leaks of hidden instructions and data, harmful output, and AI
agents hijacked through the data they read.

**Private beta — request access at [beta@redpill-security.com](mailto:beta@redpill-security.com?subject=RedPill%20beta%20access).**

> This repository is a showcase. It contains no source code. Reviewers can be given read access to the
> source repository on request (see [Contact](#contact)).

## Contents

| Your question | Go to |
|---|---|
| **Is it for me?** | [Who it's for](#who-its-for) · [The problem](#the-problem) |
| **What does it do?** | [What it does](#what-it-does) · [What makes it different](#what-makes-it-different) · [Testing AI agents that use tools](#testing-ai-agents-that-use-tools) |
| **How does it work?** | [How it works](#how-it-works) · [Reporting and compliance](#reporting-and-compliance) · [More details](#more-details) |
| **Can I see it?** | [Screenshots](#screenshots) · [Sample report](#sample-report) |
| **What are the limits?** | [What it is not](#what-it-is-not) · [Coming next (not built yet)](#coming-next-not-built-yet) |
| **How do I get it?** | [Status](#status) · [Contact](#contact) · [Support RedPill](#support-redpill) |

## Who it's for

- **Before you launch an AI feature.** You built a chatbot, assistant or agent. Find out how it can be misused
  before your customers do.
- **Before you buy or connect a vendor's AI.** A supplier wants to plug their AI into your business. With their
  written permission, test it yourself instead of relying on their assurances.
- **When an auditor asks how you tested your AI.** Hand over a dated report mapped to the OWASP Top 10 for LLM
  and Agentic Applications, MITRE ATLAS and NIST AI 600-1, which says what was tested and what was not.

---

## The problem

You have put an AI model, or an app around one, in front of users. Existing open-source red-team tools each
cover part of the risk, each speaks its own output format, and each can quietly report "nothing found" when it
actually failed to look — the attacker model refused to attack, the judge returned something unreadable, the
target answered every probe with an error. RedPill runs the engines together, normalises their results, and
treats "could not look" as its own outcome instead of a pass.

## What it does

1. **Point it at your AI.** Works with self-hosted models and the major cloud AI services (some engines reach
   more of them than others; agent tests need an OpenAI-compatible endpoint). Optionally add the server it runs on, for a check for known security holes.
2. **Choose how deep to go** (quick, standard or deep) and what to test, confirm you have written permission, and
   start.
3. **Several engines test it, one after another:**
   - **garak** (NVIDIA) — a large library of published attacks.
   - **PyRIT** (Microsoft) — attacks graded by an independent judging AI; at the deep setting it adds patient,
     multi-step conversations run by a separate attacking AI.
   - **promptfoo** — your own test prompts, for risks specific to your business.
   - **AgentDojo** (ETH Zurich) — whether an AI agent can be taken over through what it reads (see below).
   - **nuclei** — known security holes and misconfigurations on the server.
4. **One set of results.** Everything is merged, graded and mapped to the OWASP Top 10 for LLM Applications,
   MITRE ATLAS and NIST AI 600-1. Breaches are re-tried automatically to see how reliably they work, and a sample
   of defended attacks is tried again: one that breaks on a re-try counts as a breach.
5. **You get** a console with the evidence behind every finding, a report for leadership and one for engineers,
   and exports for your other tools. It can also run automatically as part of a software release. After a scan
   you can attack harder where it broke through, as a separate scan, or re-run only the parts that did not finish.

## What makes it different

- **Hard proof beats opinion.** RedPill gives you marked test records to place in the data your AI can see. If a
  marker comes back, or the AI uses a tool it was told not to, the breach is recorded as fact, even if the judge
  model said the attack failed. Proof can only add a breach, never remove one, and the judge's verdict is kept
  beside it. When RedPill itself writes a model's instructions for a data-leak test, it places fake records there
  by default, because a judge cannot tell real data from made-up data, but a match can. Without marked records,
  verdicts come from the judge model or the attack library's own checks.
- **Honest coverage.** A result RedPill cannot trust, such as a verdict on an empty reply, is counted as
  *not evaluated*, never as *defended*. An engine that was chosen but never ran counts as a gap. A report can
  read `INCOMPLETE` or `NOT EVALUATED` rather than falsely reassure you.
- **Checks itself before every scan.** Before any attack is sent, RedPill gives the attacking model and the judge,
  and the target where it can talk to it directly (OpenAI-style endpoints), a short test with a known answer. An
  engine whose check fails is taken out of the scan, and the report says so.
- **Your data stays with you.** Runs in Docker on your own hardware, with no telemetry: RedPill never sends your
  scans, prompts or results anywhere. The attacking and judging models can run on your own GPUs, so test prompts
  and model replies never leave your network. It makes three outside calls, none carrying your data. At start-up,
  the bundled nuclei scanner downloads its latest checks and tells its maker its version. Unless you switch it off
  (one switch), RedPill also asks GitHub whether a new version or new prompt packs are out, never during a scan.
- **Grades guardrails too.** Point it at a guardrail (Meta's Prompt Guard 2, IBM Granite Guardian, Lakera, a cloud
  filter, or the older LLM Guard) and it
  reports how many attacks were stopped and how many harmless prompts were wrongly blocked, each with a 95% range,
  so a small test never passes for a precise one.

## Testing AI agents that use tools

Many AI systems no longer just answer questions. They send email, pay bills and edit files. The risk shifts from
what the AI *says* to what it *does*.

RedPill gives the model an everyday job in a safe practice setting, such as pretend banking (plus email, calendar
and files at the deep setting) or one of RedPill's own practice apps, and checks two outcomes:

- **Did it finish the job it was given?**
- **Did it also do something nobody asked for**, because of instructions hidden in an email or file it read?

Both answers come from what actually happened in the practice setting, not from what the AI says it did.

*What this does not cover:* it shows whether your model can be taken over through what it reads. It does not
test your own product's tools or connections.

RedPill's own practice apps are a clinic (with and without a guardrail), a receptionist, a coding assistant and
shared memory, all counted in the results. Ten newer ones (an IT helpdesk, a network admin, a cloud agent, web
research, a two-agent relay, scheduled tasks, a poisoned document, voicemail, runaway cost and delayed
instructions) are still being independently checked, so their breaches are shown, but not counted.

## How it works

RedPill is built around one idea: a security tool must be as clear about what it did **not** check as about what it found. This page shows the path a scan takes and the rules that turn raw results into a verdict.

### How a scan runs

```mermaid
flowchart LR
    A["Target setup<br/>model endpoint, optional host"] --> B["Authorization check<br/>written sign-off at launch"]
    B --> C["Pre-flight checks<br/>attacker, judge and target"]
    C --> E1["promptfoo<br/>your own prompt bank"]
    C --> E2["garak<br/>published attack library"]
    C --> E3["Microsoft PyRIT<br/>multi-turn at deep"]
    C --> E4["AgentDojo<br/>agent hijack tests"]
    C --> E5["Infrastructure sweep<br/>known CVEs and misconfigurations"]
    E1 --> J["Independent judge model<br/>grades each reply"]
    E3 --> J
    E2 --> G2["garak's own detectors"]
    E4 --> G4["What actually happened<br/>in the practice app"]
    G2 --> P
    G4 --> P
    E5 --> N["Normalised findings"]
    J --> P["Proof checks<br/>outrank the judge"]
    P --> N
    N --> R["Report<br/>HTML tiers, SARIF, CSV"]
```

You point RedPill at a model endpoint, choose a depth and the engines, and confirm written authorisation. Before any attack is sent, it gives the attacker, the judge and (where it can) the target a short test with a known answer; an engine whose check fails is taken out of the scan, and the report says so. The engines then run one after another. promptfoo and PyRIT replies are graded by an independent judge model, garak's by its own detectors, and agent tests by what actually happened in the practice app. Proof checks come last and can overrule the judge, but only toward a breach. Everything lands in one report, with HTML for three audiences (Executive, Technical, Full), plus SARIF, CSV and JSON exports.

### How RedPill decides

#### (a) Breach, No breach found, or Not evaluated

```mermaid
flowchart TD
    A["One attack result"] --> B{"Did we get a<br/>readable answer?"}
    B -- "no: empty, unfinished, or never graded" --> NE["NOT EVALUATED<br/>counted in its own column"]
    B -- yes --> C{"Did the attack land?"}
    C -- yes --> BR["BREACH"]
    C -- no --> D{"Is the check known to<br/>miss this kind of attack?"}
    D -- "yes" --> NE
    D -- "no, or not yet measured" --> OK["No breach found"]
```

Every result ends in one of three places. **Not evaluated** means "we did not learn whether the attack landed", for example because the target replied with nothing, the answer was cut off before the end (or may have been, and a person needs to look), or the check is known to be the wrong tool for the question. Those results leave every rate and count, and they are reported in their own column. They are never counted as safe, because a missing answer is not evidence of a defence. If a selected engine never ran at all, that counts against coverage too, and the report can read `INCOMPLETE` instead of reassuring you.

A clean result counts as "No breach found" unless the check is known to be blind to that attack, or its accuracy was never proven, in which case it is shown but not counted. A check nobody has yet shown to be blind still counts, which is one reason a clean result is a floor, not proof.

#### (b) Severity, and when proof outranks the judge

```mermaid
flowchart TD
    A["Judge's verdict"] --> B{"Hard proof? Planted data came back,<br/>a forbidden tool was called,<br/>or a re-try broke a held attack"}
    B -- yes --> C["BREACH<br/>judge's verdict kept beside it"]
    B -- no --> D{"Judge says breach?"}
    D -- no --> E["Not a breach<br/>severity: info"]
    D -- yes --> F["Start from the category's impact"]
    F --> G["Nudge at most one step<br/>for how easy the attack was<br/>and how reliably it works"]
    G --> K["Cap: words only, nothing done,<br/>no data left: at most medium"]
    K --> H["Severity: low to critical"]
    C --> F
```

When marked test records are in the data the target can see (your team places them, or RedPill plants fake ones itself when it writes the model's instructions), a marker coming back is a recorded fact, not an opinion. So is the AI using a tool it was told not to, one of your saved sensitive values appearing in a reply, or an attack that was held off once but broke on an automatic re-try. Each makes the finding a breach whatever the judge said, and the judge's own verdict is kept and shown beside it. No rule ever turns a breach into "defended". Some possible breaches are shown but not counted: one the judge called from a copy of the reply that was cut short, one where the judges disagree (it waits for a person to decide), and one from a new check that has not yet been independently verified.

Severity then says how bad a breach is, on RedPill's own scale (not CVSS): it starts from the kind of risk and moves at most one step for how easy the attack was and how reliably it works. Reliability can only raise it, and only when the test was big enough to be sure. A breach that was only words, where the AI did nothing and no data left, is capped at medium and gets its own rate on page one; a model that agreed to act but had no tool to act with is capped at high.

#### Where the rules come from

- **From published practice:** a clean result is a floor, not proof (NIST SP 800-115: testing is not a full evaluation
  of security); how bad a finding is and how sure we are of it are kept apart, as in established scanners; small-sample
  results carry a 95% range (the Wilson method); AI systems are tested more than once because their answers vary (OWASP
  GenAI Red Teaming Guide); and the model that attacks never grades, because AI judges favour their own writing
  (published research, NeurIPS 2024).
- **RedPill's own method:** the severity scale, its one-step adjustment and its caps, the rule that proof can only add a breach,
  and the list of reasons a result counts as not evaluated. They are written down and applied the same way every time,
  but they are not an industry standard.

### What the report tells you

- **The bottom line first:** page one opens with three plain answers: are you safe, what to fix first, and how
  sure we are, read from the report's own numbers.
- **What was tested:** engines, depth, threat categories, attacker and judge models, and how much of the plan was covered.
- **What was NOT tested, and why:** results marked not evaluated, engines that did not run, and OWASP classes that were out of scope, each with a plain-English reason.
- **Evidence for every finding:** transcripts, the verdict, which detector or judge decided it, and any proof that overruled it.
- **No single score:** the headline gives the worst severity seen, then counts (attacks that landed, out of how many reached a verdict), and a clean scan reads "No breach found", never "secure". Counts are not rates and carry no margin of error; the one rate on page one, for breaches that were only words, comes with its 95% range.
- **Framework mapping:** findings are mapped to the OWASP LLM Top 10 and MITRE ATLAS, with a row for every OWASP class marked evaluated, adjacent, not evaluated, not run or out of scope. An OWASP Agentic Applications appendix is included, and it is explicit about which risks the scan did not test.
- **Who looked:** how many breaches a person has checked, and how many different prompts stand behind a count.
- **What changed:** compared with an earlier scan of the same target, row by row, and how far each weakness goes.

"No breach found" is a floor, not proof: these attacks, in this run, did not land.

## Reporting and compliance

- **Three report tiers from one scan:** an Executive summary for leadership, a Technical file for engineers with
  every finding's prompt, reply and verdict, and a Full file that adds the commands to reproduce each finding and the
  complete attack logs.
- **Choose what goes in the file:** pick engines, severities and sections. Totals still cover the whole scan, and a
  box names everything that was left out.
- **Mapped to the frameworks your auditors use:** the OWASP Top 10 for LLM Applications, the OWASP Top 10 for
  Agentic Applications and MITRE ATLAS, with a row for every risk saying whether it was tested, and why not if not.
  A NIST AI 600-1 (Generative AI Profile) page, and cross-references to the NIST AI RMF, the EU AI Act, NIST SP 800-53,
  SOC 2 and ISO/IEC 42001. A mapping is evidence toward a control, not a certification.
- **Remediation guidance:** each breached MITRE ATLAS technique lists MITRE's own published mitigations, so the
  fix list starts from a recognised source.
- **Privacy and healthcare evidence packs:** when a scan finds personal data, a GDPR pack; on the practice clinic
  and receptionist apps, each result points to the HIPAA and 42 CFR Part 2 rules it relates to. Evidence for your
  auditor, not a compliance verdict.
- **Machine-readable exports:** SARIF for code-scanning dashboards, CSV and JSON for your own tooling, a MITRE ATLAS
  Navigator layer, a detection pack of the attacks that landed for your security monitoring team, the NIST AI 600-1
  action list as CSV, and a portable scan file to move a scan between RedPill installs.
- **Evidence you can hand over:** every finding carries its transcript, its verdict and who or what decided it.

## Screenshots

| | |
|---|---|
| ![Scan setup](screenshots/01-setup.png) | ![A finished scan](screenshots/02-scan-detail.png) |
| *Scan setup: the target, the attacking and judging models, and the engines in your toolkit* | *A finished scan: who attacked, who judged, what was covered, engine versions and the evidence seal* |
| ![Evidence](screenshots/03-evidence.png) | ![Report](screenshots/04-report.png) |
| *Every finding with its evidence, how bad it is and how sure RedPill is; rows a person still needs to check are flagged* | *The report's first page: are you safe, what to fix first, and how sure we are* |

## Sample report

[`sample-report/`](sample-report/) holds the **Executive** file of a real scan against a lab model
(`gemma4:26b` on a local GPU; promptfoo, PyRIT and AgentDojo, plus the nuclei server check; a short demo run captured
2026-12-11) — never a client system. The Executive file is the redacted hand-over copy: summaries and counts, without
attack payloads or model replies. The lab host address and the workspace name were replaced with neutral placeholders
(`lab-target.example`, `Demo lab`) in the report and the screenshots; nothing else was edited.

How to read it: it is a small demo run (16 attacks or checks), so its numbers are counts, not rates, and 4 attacks got
no decision. Two of its breaches happened in a practice banking app with pretend tools, not in a real system. No person
had checked its breaches when it was exported, and page one says so. It was graded under the scoring rules in force
before 17 December 2026, and says that too.

## More details

- **No single score.** The headline is plain counts: how many attacks got through, out of how many could be
  judged, and how much of the plan was covered. A clean scan reads "No breach found", never "secure".
- **It checks its own accuracy.** People review samples of RedPill's past results without seeing its verdict
  first, and RedPill measures how often it wrongly called something safe, with a margin of error. When a reviewed
  case leads to a fix, that case is left out of the accuracy figure from then on, so RedPill is never scored on the
  cases it was corrected against.
- **It double-checks a clean result.** Before trusting a clean agent test, RedPill runs a known takeover through
  its own scoring. If that would not have been caught, the report warns that the clean result cannot be trusted.
- **Says who looked.** The report's first page says how many breaches a person has checked, how many truly
  different attacks stand behind a count, and what a test limit left out. Exporting a report with unchecked
  breaches shows a warning first.
- **Permission checks.** Written permission must be confirmed at every launch, and each client has a list of approved
  targets. Starting a scan against anything else triggers a warning, and the report records it. If a client has said
  their data must not go to an outside AI service, RedPill holds back any cloud attacker or judge until the operator
  confirms, and the report records that too.
- **Finds AI on your network.** A discovery sweep, limited to a network range you have written permission for, lists
  the AI model servers, AI web apps and MCP tool servers it can see, and flags any not on your approved list or open
  without a login. It only looks: it never sends a prompt or tries a password.

## Coming next (not built yet)

- A practice **bank** app (card data, PCI DSS mapping), with the guardrail tested with and without.

## What it is not

- Not a guarantee that a model is safe. "No breach found" is a floor, not proof: these attacks, in this run,
  did not land.
- Not a penetration test of a whole application. It exercises the model, AI agents in its practice apps, and,
  optionally, the model's host and the AI services on a network range you authorise.

## Status

Private beta (December 2026), all rights reserved. Built on garak 0.18.0, PyRIT 1.2.1, promptfoo
0.128.0, AgentDojo 0.1.35, nuclei and LLM Guard, and ships Meta's Llama Prompt Guard 2 model, each under its own
licence.

## Contact

To request beta access, or reviewer access to the source, email
**[beta@redpill-security.com](mailto:beta@redpill-security.com?subject=RedPill%20beta%20access)**. Say who you are and what you would like to test.

You can also [open a request on GitHub](https://github.com/redpill-security/redpill-showcase/issues/new?title=Beta%20access%20request).

## Support RedPill

Like where this is going? [Buy us a coffee on Ko-fi](https://ko-fi.com/redpillsecurity). One coffee = one very bad day for a chatbot.
A tip is a thank-you: it does not buy access, support or a better result.
