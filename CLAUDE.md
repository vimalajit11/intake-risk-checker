# Intake Risk Checker

## What this is
A single-page web tool for media localization production teams. A coordinator pastes a client
delivery brief or work order. The tool returns what is missing, what is ambiguous, a risk score,
and the exact clarifying questions to send the client before work starts.

Premise: most rework in localization is caused by bad intake, not bad execution. Catching a
missing glossary or an undefined deliverable spec before kickoff is far cheaper than catching
it at QC.

Production model: AI voice creation and lip sync dubbing, supervised by veteran freelance
adapters, directors, and mixers, on a 10 to 12 day delivery cycle.

## Stack and constraints
- Single file: index.html. All HTML, CSS, JS inline. No build step, no framework, no npm deps.
- Deployed as a static file to GitHub Pages.
- Calls the Anthropic Messages API directly from the browser.
- Model: claude-sonnet-4-6, max_tokens 2000.
- Single-shot structured generation: one API call returns JSON. This is NOT an agentic system
  and must never be described as one, in code comments or UI copy.

## API key handling
- Bring-your-own-key. User pastes their own Anthropic API key into a field.
- Key held in a JS variable for the session only. Never localStorage, never sessionStorage,
  never committed.
- Demo Mode toggle renders a pre-written sample response with no API call, so the tool is
  usable without a key.

## Input
One large textarea. Raw pasted brief text: email, work order, Slack message, notes.
It will be messy. Handle that.

## Output - model returns ONLY JSON, no prose, no markdown fences
{
  "completeness_score": 0-100,
  "risk_level": "Low" | "Medium" | "High" | "Critical",
  "summary": "one sentence",
  "missing": [
    { "field": "", "severity": "critical|important|minor", "why_it_matters": "" }
  ],
  "ambiguities": [
    { "quote": "exact phrase from the brief", "problem": "", "resolution": "" }
  ],
  "rework_risks": [
    { "risk": "", "likely_stage": "intake|adaptation|voice generation|direction and revision|mix|QC|conform|delivery", "impact": "" }
  ],
  "clarifying_questions": [ "" ]
}

## Intake fields the checker looks for
Source assets (video, audio stems, scripts, timed text); deliverable spec (formats, codecs,
platform delivery spec); languages and locales; glossary and key names/phrases list; style
guide and tone; deadline and intermediate milestones; QC and acceptance criteria; approval
workflow and a named sign-off owner; talent and casting requirements for dub; access services
requirements (SDH, audio description); content security handling.

AI voice production fields:
- Voice model approval checkpoints — who approves the generated voice, at what stage, and
  whether client sign-off is required before the full pass.
- Pronunciation and key names guide — phonetic guidance for names, places, and franchise terms,
  which synthetic voice gets wrong silently.
- Voice rights and consent documentation — whose voice the model is based on, the consent
  scope, whether it is per title or perpetual, and who holds the rights. A missing answer here
  is always critical severity: it is legal exposure, not just a quality risk.

## UI
- Clean, professional, light. Navy #215080 as accent.
- Left: textarea plus Check button. Right: results.
- Score prominent with a coloured risk band.
- Missing items grouped by severity, critical first.
- Ambiguities quote the offending phrase.
- Clarifying questions in a copy-ready block with a Copy button.
- Responsive, single column below 768px.
- Loading state during the call. Clear error state on failure.

## Demo data
Three sample briefs, written from scratch, entirely fictional. Invented studio and title names.
No real client data anywhere.
1. Vague brief missing voice rights documentation and the pronunciation guide.
2. Moderately complete brief with ambiguous voice approval language.
3. Well-formed brief that scores high.

## Non-negotiables
- No real client or production data in code or samples.
- Never describe the system as agentic.
- No localStorage or sessionStorage.
