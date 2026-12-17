---
name: "tailor-cv-for-job"
description: "Tailor Muhammed Anas's CV to a posted job (LinkedIn, Indeed, careers page, or pasted JD) via the deepen skill, save the PDF to the CV folder, and return its path plus the job link. Use for any 'tailor my cv' request, one job or many."
---

# Tailor CV for a job

Goal: a 2-page PDF CV tailored to one job posting, built only from facts on the candidate's record, saved to `/Volumes/Work/Projects/claude-code/CV/`, and handed back with the job link. The user wants a short reply, not an essay.

## One job or many?

- **One job:** run the single-job flow below yourself.
- **Several jobs (several links, or a list):** spawn one `general-purpose` subagent per job **in the same turn**, so they run in parallel. Give each subagent this whole skill's instructions plus its one job link/JD, and tell it to work non-interactively (no questions to the user). As each finishes, relay its result line. Finish with one list: `CV path — job link — location` per job (a role outside the UAE is marked `⚠ OUTSIDE UAE (<country>)`), plus its match line (X of N required) and one line per job for gaps.

## Single-job flow

### 1. Read the full JD
Never judge a job from its title. Try in order:
- WebFetch the URL.
- LinkedIn, Indeed, Oracle/Workday career sites usually block WebFetch or render client-side. Load the built-in browser in one call: `ToolSearch select:mcp__remote-devices__Claude_Browser__navigate,mcp__remote-devices__Claude_Browser__get_page_text`, navigate, then `get_page_text`. If the description hasn't loaded, call `get_page_text` once more.
- **LinkedIn job links: use the built-in extractor below instead of screenshots or `get_page_text`.** It is embedded here so it works on any machine; nothing needs to be saved on the browser or the computer.
  1. Load the tools once: `ToolSearch select:mcp__remote-devices__Claude_Browser__navigate,mcp__remote-devices__Claude_Browser__javascript_tool,mcp__remote-devices__Claude_Browser__browser_batch`.
  2. Navigate to the job URL, then run the extractor with `javascript_tool` (`action: javascript_exec`), pasting the whole script below as `text`. It waits up to 20 s for the "About the job" section, expands "Show more", and returns a JSON string `{ok,url,title,role,company,meta,method,len,jd,reason?,id,apply,applyKind,waitedMs}`. `apply` is the apply link for the job table: the decoded external apply URL, or the LinkedIn job URL for Easy Apply or when no apply button shows (closed or missing); `applyKind` is `external`, `easy_apply` or `none_closed_or_missing`. The full JD text is returned, never trimmed. `meta` holds location, work mode and salary lines when shown.
  3. If `ok` is false, `reason` says why: `login_wall`, `closed_or_missing`, `stripped_no_about_section` or `not_rendered`. Retry once, then fall back to `get_page_text`, then ask the user to paste the JD.
  4. For several jobs, use one `browser_batch` of `[navigate, javascript_tool, navigate, javascript_tool, ...]`. Keep batches to 3 or 4 jobs: the full JD text is returned, so bigger batches overflow, and a batch of 13 timed out on the last navigate (50 s deadline). The browser pane is shared, so read JDs sequentially in the main session and give subagents the JD text from files; subagents must not use the browser.
  5. Save each JD as `JD-<Company>-<role-slug>-{yyyy}-{mm}-{dd}.txt` inside that job's dated folder: `CV/{yyyy-mm-dd}/JD-<Company>-<role-slug>-{yyyy}-{mm}-{dd}.txt` (today's date; create the folder first if it doesn't exist).

```js
(async () => {
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  const clean = t => t.replace(/ /g, ' ').replace(/[ \t]+\n/g, '\n').replace(/\n{3,}/g, '\n\n').trim();
  const STOP = /\n\s*(Set alert for similar jobs|Put your best foot forward|See how you compare|Exclusive Job Seeker|About the company|Show more|Show less|Similar jobs|People also viewed|Report this job|… more)/i;
  const out = { ok: false, url: location.href, title: document.title };
  const findHeading = () => [...document.querySelectorAll('h1,h2,h3,span,div')].find(e => e.children.length === 0 && /^about the job$/i.test(e.textContent.trim()));
  let h = null, state = '';
  const t0 = Date.now();
  while (Date.now() - t0 < 20000) {
    h = findHeading();
    if (h) { state = 'found'; break; }
    const txt = document.body ? document.body.innerText : '';
    if (/authwall|login|checkpoint/.test(location.href)) { state = 'login_wall'; break; }
    if (/No longer accepting applications|no longer available|page (isn.t|is not) available/i.test(txt)) { state = 'closed_or_missing'; break; }
    await sleep(500);
  }
  if (h) {
    const btn = [...document.querySelectorAll('main button, main span[role=button]')].find(b => /^(…\s*)?(show|see) more$/i.test((b.innerText || '').trim()));
    if (btn) { btn.click(); await sleep(500); }
  }
  const m = document.title.match(/^(.*?) \| (.*?)(?: \| .*)? \| LinkedIn/);
  if (m) { out.role = m[1]; out.company = m[2]; }
  const top = (document.querySelector('main') || document.body).innerText || '';
  out.meta = clean(top.split(/About the job/i)[0]).split('\n').filter(Boolean).slice(0, 8).join(' | ').slice(0, 300);
  let jd = '', method = '';
  if (h) { let n = h; for (let i = 0; i < 8 && n.parentElement; i++) { n = n.parentElement; if (n.innerText.length > 400) { jd = n.innerText; method = 'heading+' + (i + 1); break; } } if (jd) jd = jd.replace(/^[\s\S]*?About the job\s*/i, ''); }
  if (!jd) { for (const s of ['.jobs-description__content', '#job-details', '.show-more-less-html__markup', '.jobs-box__html-content']) { const e = document.querySelector(s); if (e && e.innerText.length > 200) { jd = e.innerText; method = s; break; } } }
  jd = clean(jd); const cut = jd.search(STOP); if (cut > 200) jd = jd.slice(0, cut);
  out.method = method; out.len = jd.length; out.jd = jd; out.ok = jd.length > 200;
  if (!out.ok) out.reason = state === 'login_wall' || state === 'closed_or_missing' ? state : (document.title && document.querySelector('main') ? 'stripped_no_about_section' : 'not_rendered');
  const ab = [...document.querySelectorAll('a,button')].find(e => /^\s*(easy apply|apply)\b/i.test(e.innerText || ''));
  let ap = 'no_apply_button';
  if (ab) { const hr = ab.href || null; if (!hr) ap = 'EASY_APPLY'; else { const u = new URL(hr); ap = u.searchParams.get('url') ? decodeURIComponent(u.searchParams.get('url')) : hr; } }
  const jid = (location.pathname.match(/view\/(\d+)/) || [])[1];
  const jobUrl = jid ? ('https://www.linkedin.com/jobs/view/' + jid + '/') : location.href;
  out.id = jid || null;
  out.applyKind = ap === 'EASY_APPLY' ? 'easy_apply' : (ap === 'no_apply_button' ? 'none_closed_or_missing' : 'external');
  out.apply = (ap === 'EASY_APPLY' || ap === 'no_apply_button') ? jobUrl : ap;
  out.waitedMs = Date.now() - t0;
  return JSON.stringify(out);
})()
```

  **Apply link (every job table needs it):** the extractor above already returns it as `apply` (the same run, no separate script). Use it as the job's `apply_route`.

```js
(() => { const b = [...document.querySelectorAll('a,button')].find(e => /^\s*(easy apply|apply)\b/i.test(e.innerText || '')); if (!b) return 'no_apply_button'; const href = b.href || null; if (!href) return 'EASY_APPLY'; const u = new URL(href); return u.searchParams.get('url') ? decodeURIComponent(u.searchParams.get('url')) : href; })()
```

- Attachment or pasted text: read it directly.

Capture: company, exact title, location (city and country) and on-site/remote, salary if shown, must-haves, nice-to-haves, and any application instructions (for example "list role and stack per project").

### 1b. Match check (LinkedIn style: requirement by requirement)
Judge the fit the way LinkedIn's match analysis does. List the JD's own required qualifications and its preferred / nice-to-have ones, as written, and mark each against `career-skill-directory.md`:
- **✓** on the record. A "one of Python / TypeScript / Java / C#" requirement is met by one of them. "Software engineering with substantial testing responsibilities" counts as met by an engineer who did that work.
- **?** transferable evidence is on the record but the JD's exact term isn't there. Say in a few words what the evidence is.
- **✗** the item is on §5's not-on-record list, or it is a hard eligibility rule (spoken Arabic, UAE-National-only, part-time only).
Summarise as "Matches X of N required, Y of M preferred" and derive the verdict from it: Apply when about 80% or more of the required items are ✓ and no core requirement is ✗, Maybe for roughly 50–79%, Low below that. Judge from the whole record, not from his LinkedIn profile text: LinkedIn marks "?" where a profile is silent, but the directory knows more. Never credit a §5 skill to turn a ✗ into a ✓.
Title, seniority, contract vs full-time, culture, agency vs direct employer and on-site/remote mode are not scored and don't move the verdict. State them on one "For your judgment" line and leave the decision to him.
Location is always stated. A role based outside the UAE, including a remote role tied to another country, is highlighted as `⚠ OUTSIDE UAE (<country>)` everywhere the job appears (reply, log, tracker Doc). A remote role open to UAE candidates is not flagged; just say "remote".
If the request is only "is this a good fit", stop after this step: reply with the checklist, the location and the judgment line, log the row as `not built`, and offer to build the CV.

### 2. Pick the professional (don't ask)
Choose the person on the hiring side whose judgment decides this hire: a specific archetype, never a real person. Examples from past runs: "engineering manager of a fintech payments squad", "healthtech CTO hiring a technical architect", "IT-services technical recruiter". Prefer the hiring manager for the team over a generic recruiter, unless the posting is from an agency or IT services firm.

### 3. Invoke deepen
Call the `deepen` skill with args that already name the goal and the professional, so it skips its lens question:
`Tailor Muhammed Anas's CV for <title> at <company> (<link>), as <professional>. JD summary: <must-haves / nice-to-haves>.`
The user's request to tailor the CV is the go-ahead, so treat deepen's gate as **Run it** and don't stop to ask. Keep its brief short. In a subagent, skip sending the brief to the user.

The prompt deepen writes must carry these acceptance criteria, at minimum:
1. Every claim traces to the candidate's record.
2. JD keywords that are on the record appear in the PDF text (`pdftotext | grep`).
3. JD skills that are *not* on the record are not claimed (list them explicitly).
4. Exactly 2 pages, page 2 reasonably full (`pdfinfo`, plus a `pdftoppm -r 50` thumbnail you look at).
5. Any role-specific check the JD invites (years stated vs role dates, payments evidence near the top, role + stack per project, and so on).
6. Recruiter-quality checks: skills table at most 5 rows and about 25 terms; major bullets say the business reason or outcome when the record supports it; no bare noun-fragment bullets; leadership shown for lead/senior roles using only recorded facts.

### 4. Execute the prompt

**Record (the only allowed sources of facts):**
- **`/Volumes/Work/Projects/claude-code/CV/career-skill-directory.md` is the primary record and wins over any other line in this skill if they conflict** (the project copy `CV/career-skill-directory.md` is a mirror). Read it first. Its tags decide what may go on a CV:
  - **`[Do not add to CV]`**: background only. Never write it, or anything derived from it, onto a CV.
  - **`[Use when JD demands: fintech or payments roles only]`** (Namshi gateway names, routing and failover, payment-flow detail): write it ONLY on fintech or payments-related roles (payments, PSP, gateway, checkout, BNPL, banking or wallet roles). On every other role keep the general "card and BNPL gateway integrations" wording, even if the JD mentions payments in passing.
  - **`[Use when JD demands]`** (for example the GSK client name): write it only when the JD asks for that detail; otherwise use the general wording.
  - **Sync check:** at the start of a run, compare the computer copy with the project copy (content and last-changed time). If they differ, use the newer one, copy it over the older one and say so in one line; if you can't tell which is newer, ask. When the user confirms a new fact or changes the directory, write the change to BOTH copies, and also to memory if it is a durable fact.
- **`/Volumes/Work/Projects/claude-code/CV/career-skill-directory.md` is the primary record** (project copy: `CV/career-skill-directory.md`): hard rules, skills on record, the not-on-record list, approved role bullets, projects, leadership evidence, plus job-hunt background. Read it first. **Anything tagged `[Do not add to CV]` in that file is background only: never write it, or anything derived from it, onto a CV** (use it elsewhere only if the user asks). When the user confirms a new fact in chat, add it to that file as well as memory, tagging it `[Do not add to CV]` if it is not CV material.
- The master CV in `/Volumes/Work/Projects/claude-code/CV/` root (newest `YYYY-MM-DD-ANAS-CV.pdf` or `2026-ANAS-CV-N.pdf`, run `pdftotext`). **Tailored CVs are never a source of facts**: anything company-named, or under `OLD/`, `output/` or dated folders like `2026-11-09/`, may carry earlier mistakes. Never copy a skill or claim from them.
- The candidate's public repos when a project is described (for example `github.com/techmanasi/ai-sdlc-helper`).
- Memory (`/topics/career-history.md`, the project copies of `career-achievements.md`/`career-history.md`) and the project docs `CV/2026-ANAS-CV-2.md`/`CV/2026-AUG-ANAS-CV.md` are historical wording references only (2026-12-10): everything in them worth keeping is already folded into `career-skill-directory.md`. Don't re-consult them as a parallel fact source — if anything in them conflicts with `career-skill-directory.md`, the master file wins.

Anything else the user has confirmed in conversation also counts.

For ai-sdlc-helper, always read `/Volumes/Work/Projects/claude-code/CV/ai-sdlc-helper-facts.md` for the current description.

**Never claimed (the user confirmed he has never used these):** Terraform, Elasticsearch/OpenSearch. Treat any skill the user says he hasn't used the same way and add it to this list.

**Hard rules:**
- **Zero fabrication.** Every term in the skills table must appear in a record source above. Before adding any JD keyword to the skills table or summary, find it in the record; if you can't, it goes in the gaps line of the reply, never in the CV. When in doubt, leave it out.
- No Golden Visa line unless the user asks for it for that CV.
- The header name is `MUHAMMED ANAS I`. Never write "Anju".
- Never claim a skill, tool, metric, title or outcome that isn't on the record, not even a softer version of it ("exposure to…"). Gaps go in the reply, never in the CV.
- Watch for small inflations reviewers keep catching: "instituted", "owned architecture", "design-level", "mentored", "speeding up onboarding", made-up outcomes like "eliminating duplicates", and merging facts from two employers into one sentence.
- Go is NOT claimed on any new CV: the user is still ramping up on it. Never write "working knowledge" or "exposure to" Go; list it in the gaps line. (CVs already made are left as they are.) Python is "ETL jobs".
- Location is Dubai, UAE. Add "Available immediately for on-site work in Dubai" only for on-site roles. Drop "open to remote" for on-site roles.

**Tailoring:**
**Recruiter-negatives to avoid (an expert recruiter flagged these):**
- *Technology salad:* keep the skills table to at most 5 rows and about 25 terms: the JD matches plus his real core (Node.js/TypeScript, PostgreSQL/MySQL, AWS, event-driven, payments). One-off or lightly used tools (Preact, Google ADK, Jira Zephyr Scale, MCP, and the like) go in the project or role bullets only, not the table, unless the JD asks for them.
- *Hidden ownership:* every bullet is a full statement of what he did, starting with a strong verb ("Led", "Designed and built", "Introduced", "Changed"). No "responsible for" or "we did". Rewrite or delete bare fragments such as "COD/refund reconciliation."
- *Senior engineer burying business knowledge:* for senior roles, each major bullet states what the work was for (the business problem or effect, such as protecting checkout success, avoiding duplicate shipments, cutting audit effort) when the record supports it. Put the business context before the technical detail. Do not invent outcomes, and add no numbers to payments claims (his preference); drop the "so that" clause rather than guess.
- *Tech lead with no people impact:* for lead, manager or senior roles, check memory for recorded examples of engineers he grew, unblocked or handed work to. If none exist, ask him once (AskUserQuestion, or in the reply) for 1-2 real examples from Namshi or Medable; the background memory pass will file them. Until he gives them, claim only what is on record (led the squad, code reviews) and never write "mentored" or similar. Don't spend the CV justifying technical decisions.

- Reorder rather than invent. Rewrite the summary in the JD's language. Order the skills rows to match the JD's sections. Lead each role with the bullets that match.
- **Employment History is always in reverse-chronological order (most recent role first, newest dates at the top), on every CV.** Never move an older role above a newer one, even when its domain matches the JD: out-of-order dates confuse human recruiters, and the order does nothing for ATS parsing. Show the fit through the summary, the skills rows and which bullets lead inside each role instead.

**Build:**
Write HTML in the scratchpad, editing with Python find-and-replace that asserts each match occurs exactly once. Render with Playwright:
```js
const {chromium}=require('playwright');(async()=>{const b=await chromium.launch();const p=await b.newPage();
await p.goto('file://'+process.argv[2]);await p.pdf({path:process.argv[3],format:'A4',preferCSSPageSize:true});await b.close();})();
```
Use this CSS so every CV looks the same:
```css
@page { size: A4; margin: 14mm 15mm; }
body { font-family: Arial, Helvetica, sans-serif; font-size: 10pt; line-height: 1.33; color:#111; background:#fff; margin:0; }
h1 { font-size: 23pt; margin: 0; letter-spacing: .6px; color:#14263f; }
.title { font-size: 11pt; color:#1f4e79; font-weight: bold; margin: 2px 0 4px; }
.contact { font-size: 9.6pt; color:#333; }
h2 { break-after: avoid; font-size: 10.5pt; text-transform: uppercase; letter-spacing: 1.4px; color:#1f4e79; border-bottom: 1.5px solid #1f4e79; padding-bottom: 2px; margin: 14px 0 6px; }
.core { font-weight: bold; color:#14263f; margin: 0 0 5px; } .sk { margin: 3px 0; } .sk b { color:#14263f; }
.jh { display:flex; justify-content: space-between; break-after: avoid; }
.job { margin-top: 9px; } li { break-inside: avoid; margin: 1.5px 0; } .jt,.jd,.co { break-after: avoid; }
.jt { font-weight: bold; color:#14263f; font-size: 10.4pt; } .jd { color:#444; font-size: 9.6pt; } .co { font-style: italic; color:#444; font-size: 9.6pt; margin: 2px 0; }
ul { margin: 3px 0; padding-left: 17px; } .stack { font-size: 9.4pt; color:#333; break-before: avoid; }
table.sk { border-collapse: collapse; width:100%; } table.sk td { vertical-align: top; padding: 1.5px 0; } table.sk td:first-child { font-weight: bold; width: 25%; }
p { margin: 3px 0; }
```

Sections, in order:
1. Header, as plain text lines: name; a target-title line (for example "Senior Backend Engineer | Payments Platform"); one line with phone | email | city; one line with LinkedIn | GitHub (linkedin.com/in/muhammed-anas-598b7518); one availability line. Never split contact items across separate blocks or put a lone "|" on its own line.
2. Professional Summary
3. Technical Skills, as text, not chips or a grid: first a bold one-line "Core" strip of 6 to 8 headline terms from the JD that are on the record, separated by " · "; then 4 labelled rows (bold category, then terms, then one short clause saying where each was used, using only recorded facts and the same wording as the role bullets). Keep the earlier 5-row and about-25-term limits. In rows that name Namshi, do not list AWS SQS.
4. Employment History, with an italic company line and a Stack line per role. Group pre-2016 roles as "Earlier roles".
5. Open Source / Projects
6. Education

If the CV runs to 3 pages, condense the earlier roles and trim weak bullets; don't shrink the font.

**ATS-safe and human-appealing design (always apply):** one column, top to bottom; standard headings (Professional Summary, Technical Skills, Employment History, Open Source / Projects, Education); each role as one line "Company, City — Title" with dates right-aligned on the same line, then an italic company line, bullets, and a Stack line. Make it look good with type and spacing only: one navy accent for the name, section headings and rules, grey dates, generous even spacing, a 3 to 4 line summary whose first sentence states level and domain. Never use icons, photos, skill bars or ratings, pills or chips, multi-column grids, text boxes, text inside images, or key content in headers or footers. Skill terms must appear as selectable plain text. After rendering, run `pdftotext` (not -layout) and check the header and skills read in the right order, then look at the page thumbnails.

**Fabrication gate (before review):** run `pdftotext <pdf> - | grep -inwE '<pattern>'`, where the pattern lists every JD skill that is not on the record plus the Never claimed list. Any hit, other than a substring false positive such as "Preact" or "JavaScript", is a FAIL. Remove it and re-render before going on.

### 5. Independent review
Spawn an Agent with `model: "sonnet"`, `subagent_type: "general-purpose"`. Give it only:
- the goal
- the JD requirements
- the acceptance criteria
- the PDF path
- the record: file paths, plus the memory facts pasted inline, because the reviewer can't read your memory, plus the master CV's full skills section pasted inline
- the Never claimed list and the JD-skills-not-on-record list

Tell the reviewer to check every skills-table term and summary claim against that record, term by term. Never tell it to assume the master CV covers something; anything it can't find in the pasted record is a FAIL for you to verify.

It returns PASS/FAIL for each criterion, with the commands it ran. Fix real FAILs and re-render.

Ignore a flag only when you have personally found the fact in a record source, not just because it appeared in an earlier tailored CV. Ignore its usual flags on the trailing "I" in the name and on the Dubai/availability line; both are the candidate's standard.

### 6. Save and share
- **Dated folder:** every CV, JD and cover letter for a job goes inside `CV/{yyyy-mm-dd}/` (today's date) — never loose in the CV root. Create the folder first if it doesn't exist (`device_bash: mkdir -p`).
- **Filename:** `CV-{Company}-{role-slug}-{yyyy}-{mm}-{dd}.pdf` — the shared `{type}-{company}-{position}-{date}` pattern (see CLAUDE.md), type first. Company comes first after the type, no spaces (for example `CV-Lean-senior-swe-2026-11-02.pdf`). When the employer is hidden, use the posting's best identifier. JD and CL files for the same job follow the same pattern.
- Call `SendUserFile` on the PDF (`status: normal`, `display: attach`). Then call `mcp__remote-devices__device_commit_files` with the returned `fileUuid`, writing to `/Volumes/Work/Projects/claude-code/CV/{yyyy-mm-dd}/<filename>` (load the tool via ToolSearch if needed).
- If the computer isn't linked, say so in one line. The file is still in the chat.

### 6b. Log it (master CSV, every job, every time)
This skill's own master log is `/Volumes/Work/Projects/claude-code/CV/jobs-log.csv`. `uae-job-search-apify` keeps its own separate log, `jobs-search-log.csv`, in the same folder (split out on 2026-12-11) — never write to it, but check it first when fetching a JD: if this `job_link` already has a `jd_file` saved there (an apify round may have saved one for an Apply/Consider-tier job), reuse that file instead of re-fetching, and treat a job already in it as seen for dedup. Never create a new version of `jobs-log.csv` (no `-v7`, no dated copy). Append in place with a short python csv script via `device_bash` (read the header first, add rows, write back; do not rebuild from tool output).
- Header (same in both files): `date,folder,company,role,location,work_mode,salary,job_link,apply_route,jd_file,cv_file,cl_file,match,gaps,review,status,notes,source,verdict`. `folder` is the dated subfolder (e.g. `2026-12-01`); `source` identifies what produced the row (`tailor-cv-for-job`, etc.); `verdict` is Apply/Maybe/Low/Skip/JD not read, taken from the match check in Step 1b (never from title, level or contract type), and separate from `status` (CV ready / Applied / not built). `location` is always filled (city, country); when the role is outside the UAE start it with `⚠ OUTSIDE UAE – ` and begin `notes` with the same flag. Put the checklist result in `match` (for example `7/9 required, 2/5 preferred`) and the "for your judgment" items (contract, level, agency, work mode) in `notes`.
- Add one row for EVERY job in the request: built CVs (status `CV ready`), reused CVs, and skipped or duplicate jobs (status `not built`, reason in notes). A job already in `jobs-log.csv` (same job_link) is updated, not duplicated; never overwrite a human-set `status` value.
- `cv_file`, `jd_file`, `cl_file` are paths relative to the CV folder, including the dated folder (for example `2026-12-01/CV-Acme-backend-engineer-2026-12-01.pdf`). Save the condensed JD as a `.txt` next to the CV for every job and log its path, unless a `jd_file` is already recorded for this `job_link` in `jobs-search-log.csv` — then reuse it and only save a fresh one if that file is missing or empty.
- `job_link` and `apply_route` are mandatory (Easy Apply, or the decoded apply URL).
- When cover letters or screening answers are produced later, fill `cl_file` on the same row.
- When appending a row to the tracker Doc ("Dubai Jobhunt — Tailored CVs Tracker", columns Date | Job Title | CV Name | Location | Apply Link), always fill the Location cell, and start it with `⚠ OUTSIDE UAE – ` when the role is outside the UAE.

### 7. Reply (keep it short)
```
CV: /Volumes/Work/Projects/claude-code/CV/{yyyy-mm-dd}/<filename>
Job: <link>
Location: <city, country> (write `⚠ OUTSIDE UAE (<country>)` when the role is not in the UAE)
Match: X of N required · Y of M preferred
Review: 1 PASS · 2 PASS · 3 PASS · 4 PASS (+ any unresolved FAIL)
Not claimed (gaps): <comma list of JD skills not on the record>
```
Add one "For your judgment" line: contract vs full-time, seniority and title vs his level, agency vs direct employer, on-site/hybrid/remote, culture, a 6-day week, salary if shown. Mention these only; give no verdict on them.

Don't apply to the job, send any message, or write a cover letter unless the user asks. Cover letters, when asked for, mention strengths only.