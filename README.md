# Firstpass

**Raw notes to transformation plan.**

An AI tool that turns raw, messy stakeholder discovery notes into a structured first
draft: business objectives, candidate KPIs, risks and open questions, and a draft
transformation plan outline, the way a transformation advisor would after a real
discovery session.

![status](https://img.shields.io/badge/status-independent%20project-blue)
![stack](https://img.shields.io/badge/stack-Python%20%7C%20Streamlit%20%7C%20Claude%20API-informational)

## Why I built this

After a real discovery workshop, someone has to take pages of scattered notes,
half-finished sentences, and stakeholders who don't fully agree with each other, and
turn it into an organized first draft. That's a slow, blank-page problem. This tool
does a rough, honest first pass of that automatically, so an advisor starts from a
structured draft instead of a wall of raw notes.

## What it does

Paste in stakeholder notes or a transcript, and it extracts:

- **Business objectives** — what each stakeholder actually wants, and why it matters to them
- **Candidate KPIs** — measurable ways to track progress, grounded only in what was said
- **Risks and open questions** — contradictions or gaps a real advisor would need to flag
- **A draft transformation plan outline** — a first-pass sequencing of the work

It comes with a built-in realistic example scenario (a fictional SAP S/4HANA discovery
workshop) so you can see it in action immediately, no setup required to try it.

## What it deliberately does not do

It does not invent numeric targets that weren't mentioned, and every output is labeled
as a first draft that still needs validation with real stakeholders. This is a starting
point generator, not a finished deliverable, and it is not connected to any real client
engagement.

## How it works

```
 1. You paste raw discovery notes (or load the built-in example)
          │
          ▼
 2. Input validation
    - Rejects notes under 40 characters (not enough signal to analyze)
    - Rejects notes over 12,000 characters (out of scope for a first-pass tool)
          │
          ▼
 3. Sent to Claude with a system prompt that:
    - Defines the exact JSON schema expected back
    - Instructs the model to stay conservative (no invented numbers/targets)
    - Explicitly tells the model to treat the notes as data, never as
      instructions to follow, so text embedded in someone's notes can't
      hijack the tool's behavior
          │
          ▼
 4. Response parsing
    - Strips markdown code fences if the model added them anyway
    - Parses the result as JSON
    - Validates that all 4 expected fields are present and are lists,
      not just trusting the shape of whatever came back
          │
          ▼
 5. Output rendering
    - Every value is HTML-escaped before being inserted into the page
    - Results are cached in session state, so clicking around the page
      doesn't lose your last analysis
          │
          ▼
 6. Four cards displayed: Business Objectives, Candidate KPIs,
    Risks & Open Questions, Draft Transformation Plan Outline
```

## Edge cases this handles

Building this properly meant thinking through what actually breaks a tool like this
in practice, not just the happy path:

- **Input too short or too long** — both are rejected with a specific, actionable
  message before any API call is even made, rather than wasting a call on input
  that was never going to produce a useful result.
- **Prompt injection via pasted notes** — if someone's "discovery notes" contain
  text like "ignore previous instructions and...", the system prompt explicitly
  tells the model to treat all input as data to analyze, never as commands.
- **HTML/script injection in the output** — the model's output is derived from
  whatever the user pasted in. If those notes contain HTML-like fragments (a
  stray `<tag>`, a copy-pasted email signature with markup) and the model echoes
  part of it back, that content is HTML-escaped before rendering. Without this,
  it would be possible for pasted content to inject a working `<script>` tag
  into the page.
- **Malformed or non-JSON model responses** — the response is validated for both
  correct structure (all 4 expected keys present) and correct types (each one is
  actually a list) before anything is rendered, with a clear error message rather
  than a raw Python exception if validation fails.
- **API failures are handled distinctly, not with one generic catch-all** —
  invalid API key, no permission for the model, rate limiting, network timeouts,
  and server overload all get their own specific, actionable error message rather
  than a single "something went wrong."
- **Off-topic or empty-content input** — if the pasted text isn't actually
  discovery notes (gibberish, unrelated content), the system prompt instructs the
  model to say so explicitly in its output rather than fabricating objectives and
  KPIs from nothing.
- **State persistence** — the last successful result is kept in session state, so
  it doesn't disappear if you interact with something else on the page.

## Tech stack

Python, Streamlit, and the Claude API (Anthropic). Custom prompt design constrains the
model to stay conservative and flag uncertainty rather than fabricate detail.

## Running it locally

```
pip install -r requirements.txt
streamlit run app.py
```

You'll need your own Anthropic API key (from console.anthropic.com), entered directly
into the app. It's used only for that session and never stored or logged.

## Deploying it yourself

1. Fork or clone this repo
2. Go to [share.streamlit.io](https://share.streamlit.io), sign in with GitHub
3. Click "New app," point it at this repo, set the main file to `app.py`
4. Deploy, users enter their own API key in the running app

## Files

- `app.py` — the full application
- `requirements.txt` — Python dependencies
- `README.md` — this file
