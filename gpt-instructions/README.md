# AI Newsroom Prompt Configuration

This set contains copy-ready prompt configurations for the three skills in the workflow:

1. `$news-gatherer` — search and deep research
2. `$editor-in-chief` — draft and format
3. `$fact-checker` — verify claims and decide whether the draft is ready

`draft-template.md` is the shared scaffold behind all three configurations. The individual files fill that scaffold with role-specific inputs, rules, checks, and handoff formats.

## Scheduled-task workflow

Use this gated sequence:

1. Pass the orchestrator's assignment to `$news-gatherer`.
2. Pass the complete research packet to `$editor-in-chief` in `DRAFT` mode. It produces both a provisional story and a candidate brief JSON object, but writes no file.
3. Pass the research packet and the editor's complete output to `$fact-checker`. It audits the story and the candidate JSON together.
4. If the decision is `REVISE`, return the report to `$editor-in-chief` in `DRAFT` mode, then fact-check the complete revision again. If it is `BLOCK`, stop and request new reporting or a scope decision.
5. Only after a `PASS`, call `$editor-in-chief` in `EXPORT` mode with the passed draft, candidate JSON, and fact-check report. It writes the already-approved JSON unchanged as `brief_[TIMESTAMP].json` in the scheduled task's project directory.

The editor must never write the file before `PASS`. It must not rewrite or regenerate any JSON field after `PASS`, because doing so would create unverified publication content. The orchestrator—not a skill interpreting prose loosely—should enforce this branch.

## News-type diversity guardrail

On scheduled runs, `$news-gatherer` searches all five fixed news types as separate research lanes before choosing a lead. It ranks only candidates that meet the normal evidence, recency, and newsworthiness standards; diversity never justifies publishing a weaker or unsupported story.

The gatherer uses a projected 20-briefing window consisting of the new candidate plus the 19 most recent qualified or published briefs. `PRODUCT & RELEASES` should not exceed 40% of that window. The guardrail may be overridden only when every non-product lane lacks a qualified candidate, and the research packet must record the reason. Classification still follows the central event, so stories are never relabeled to satisfy the target.

## Shared runtime inputs

- `assignment`: the story request or scheduled task
- `as_of`: date and time at which the work must be current, including time zone
- `audience`: intended reader
- `publication_profile`: voice, style guide, length, format, and prohibited practices
- `source_policy`: allowed, preferred, or blocked source types and minimum corroboration rules
- `deadline`: delivery deadline
- `prior_output`: the complete output from the previous skill, when applicable
- `workflow_mode`: `DRAFT` or `EXPORT` for `$editor-in-chief`
- `scheduled_task_project_directory`: the resolved local directory where an approved brief may be written

If a required input is missing, the skill should state the smallest reasonable assumption and continue when safe. It should stop only when the missing information would materially change the story, create a legal or safety risk, or make reliable verification impossible.

## Handoff rule

Never drop source URLs, access dates, quotations, dates, units, uncertainty, or contradictions between stages. Each skill must separate sourced facts from analysis and clearly label anything unresolved.

## JSON output contract

An approved brief uses exactly these top-level keys:

```json
{
  "headline": "String",
  "summary": "String",
  "overview": "String",
  "analysis": "String",
  "key_takeaways": ["Takeaway 1", "Takeaway 2", "Takeaway 3"],
  "news_type": "BREAKTHROUGHS",
  "category": "LLMS & REASONING",
  "sources": ["Source 1"],
  "url": "https://example.com/article",
  "published_date": "Oct 01, 2026",
  "primary_citations_repositories": [
    {
      "label": "Primary artifact",
      "url": "https://example.com/artifact",
      "type": "CITATION",
      "verified": true
    }
  ]
}
```

`news_type` is exactly one of `BREAKTHROUGHS`, `PRODUCT & RELEASES`, `OPEN SOURCE`, `POLICY & SAFETY`, or `HARDWARE & COMPUTE`. `category` is exactly one of `LLMS & REASONING`, `VISION & MULTIMODAL`, `AUTONOMOUS AGENTS`, `ROBOTICS & EMBODIMENT`, `AI CHIPS & SILICON`, or `NEURO-SYMBOLIC`. `ALL` is never stored; it is a UI-only filter meaning no restriction.

`summary` is the short card teaser. `overview` provides factual context, `analysis` explains supported significance while distinguishing interpretation from fact, and `key_takeaways` contains three to five concise, non-repetitive items.

The `url` value is only the raw canonical web address for the principal source. It must start with `https://` and must not contain a label, Markdown link syntax such as `[text](url)`, angle brackets, or surrounding whitespace. The scheduled workflow must provide a real resolved project directory and file-write capability; prompt instructions alone cannot create a local file without that capability.

The `published_date` value refers to that principal source article. Use its verified publication date in `MMM DD, YYYY` format, such as `Oct 01, 2026`. If the exact publication date cannot be verified, use the JSON literal `null`; do not substitute an access date, event date, estimated date, or merely updated date.

Source names should be stable across briefings. When two labels are highly likely to identify the same publisher or organization, group them and use the label most frequently present in previous briefing files. For example, use `Google` for `Google.org` when prior briefing usage favors `Google` and the identity match is supported. If history is tied or unavailable, use the official name. Keep ambiguous or independently branded sources separate rather than over-merging them.

`primary_citations_repositories` may be empty. Otherwise, every entry identifies a directly inspected primary artifact with a raw `https://` URL, type `CITATION` or `REPOSITORY`, and boolean `verified: true` only after the fact-checker confirms that the artifact resolves and materially supports the briefing. The top-level `url` remains the “View Article” destination; avoid duplicating it in the artifact array unless it is itself a primary artifact and inclusion adds meaningful value.

## Application work still required

These prompt and skill contracts do not implement the interface or persistence layer. The application still needs a database migration for the expanded schema; indexes and queries for `news_type` and `category`; `ALL` filter behavior and counts; API or serialization updates; rendering for overview, analysis, takeaways, and verified artifact links; hiding the artifact section for an empty array; and fallback or migration handling for older five-field briefing records.
