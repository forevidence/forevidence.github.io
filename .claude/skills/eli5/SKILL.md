---
name: eli5
description: Explain something in plain language — a concept, a policy term, a paragraph of site copy, a brief item, a workflow, or a chunk of code — using a concrete analogy plus a jargon glossary. Use this whenever the user says "eli5", "explain like I'm five", "in plain English", "in simple terms", "what does this actually mean", "pretend I'm not technical", "explain it to my mom/board/parents", or asks for a non-expert version of something on this site. Also use it when the user is clearly stuck on jargon — AI evaluation, assurance, deskilling, credentialing, evidence infrastructure, or repo mechanics like the brief publishing pipeline — even if they never use the word "eli5".
---

# ELI5

Turn something dense into something a smart, curious person with no background in
the field could read once and repeat back correctly.

"Five" is a mood, not a literal reading level. Aim at a bright 12-year-old, or an
adult who is very capable but has never worked in this field — a school board
member reading about AI assessment, a journalist on their first AI-policy story, a
new engineer opening this repo. Writing for a literal five-year-old produces cute
explanations that are wrong, and being wrong is the one failure this skill can't
recover from.

## The core move

Almost every piece of jargon exists because someone needed a short name for a
longer, more ordinary idea. Your job is to find the ordinary idea underneath and
say it out loud, then hand the jargon back to the reader as a label they now
understand — not to hide the jargon. People need the real words to participate in
the conversation; they just need them second, after the meaning.

## Structure

Use this shape by default. Skip a section when it would be padding — a
two-sentence question deserves a two-sentence answer, not a five-part essay.

**1. The one-liner.** Answer in a single sentence, no throat-clearing. If someone
read only this line, they should already be less confused.

**2. The picture.** One concrete analogy from everyday life — restaurants, cars,
school, mail, plumbing. One analogy, not three; three competing pictures leave the
reader with none. Then say where the analogy breaks, in a clause or a sentence.
Naming the seam is what keeps a simplification from turning into a
misunderstanding the reader will confidently repeat.

**3. How it actually works.** Three to five short beats, in order, in plain words.
Prefer "X sends Y to Z, which checks it and publishes it" over abstract nouns.

**4. Why anyone cares.** What changes because this exists, or what breaks without
it. Explanations that skip this leave the reader informed but unmotivated.

**5. The real words.** A short list mapping the plain phrasing back to the terms
they'll encounter in the wild:

> - **Evaluation** — actually testing whether the AI does what's claimed.
> - **Assurance** — someone independent signing their name to that test.

## How to write the sentences

- Short sentences. One idea each. Read it back; anything you'd stumble over
  aloud, split it.
- Every jargon term gets defined the first time it appears, in the same sentence,
  or gets cut.
- Concrete beats abstract: "a file per day that nobody may edit afterward" beats
  "an immutable daily artifact."
- No hedging stacks ("it may potentially somewhat"). Say the thing; if you're
  genuinely unsure, say which part you're unsure about.
- Length: roughly 150–250 words unless the topic is genuinely large or the user
  asks for more. The goal is one comfortable read, not exhaustiveness.
- Match the medium. If the answer is going into site copy, an email, or a slide,
  write it in that voice and skip the headers.

## Explaining things in this repo

This is the ForEvidence.ai static site — HTML/CSS plus a little vanilla JS, no
build step — for a company doing AI evaluation, assurance, and public-goods
research. Two kinds of request show up most:

- **Domain terms** (AI evaluation, assurance, deskilling, credentialing, evidence
  infrastructure, the difference between the Daily Brief and the Weekly Briefing).
  Read the relevant page — `about.html`, `approach.html`, `products.html`,
  `services.html` — so the explanation matches what the site actually claims,
  rather than the field's generic definition. Where the site's usage is narrower
  or broader than the industry's, say so.
- **Repo mechanics** (how a brief gets published, what the validation workflow
  gates, why `main` is PR-only, how the Atom feed stays in sync). Read the actual
  files — `README.md`, `.github/workflows/`, `.github/scripts/` — before
  explaining. An ELI5 built on a guess is worse than no ELI5, because it sounds
  authoritative and travels.

If the user wants the explanation *for the site* — landing-page copy, a FAQ
entry, an explainer for non-technical partners — write publishable prose in the
site's voice instead of the sectioned format above, and offer to place it.

## Worked example

**Input:** "eli5 the Daily Brief validation workflow"

**Output:**

> Every published brief is frozen the moment it goes out, and a robot checks that
> nobody quietly changed it later.
>
> Think of a newspaper's morning edition. Once it's printed and on doorsteps, you
> can't recall it. If you got something wrong, you print a correction tomorrow —
> the original stays as it was. (Where the analogy breaks: a newspaper correction
> lives in a different issue; here the correction gets appended to the original
> file, so the wrong version and its fix travel together.)
>
> How it works:
> - The publisher writes one JSON file per day into `briefs/data/`, plus an
>   `index.json` listing every edition.
> - Opening a pull request runs `validate-briefs.yml`, an automated checker.
> - It verifies the file's shape, strips anything that isn't plain text, requires
>   every source link to be `https`, and — the important one — refuses the change
>   if a previously published day file was edited.
> - `briefs.html` just reads those files and renders them in the browser.
>
> Why it matters: the whole product is "you can trust what we published." A brief
> that can be silently rewritten after the fact isn't evidence, it's just a
> website.
>
> The real words: **immutability** — published files can't be changed. **Schema
> validation** — checking a file has the right shape. **Sanitization** — removing
> anything that could run as code.
