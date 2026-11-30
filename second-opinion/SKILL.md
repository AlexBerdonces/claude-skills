---
name: second-opinion
description: Cross-checks an important result from your AI assistant (an audit, a diagnosis, a plan, code, figures) against a second AI model of your choice, then verifies every disagreement against real evidence before telling you what changes. Use it when the user says "second opinion", "cross-check this with another AI", "ask Gemini / ChatGPT / another model", or before publishing or deciding on something that matters.
---

# Second opinion

A second AI model is used as an **independent reviewer, never as a source**. Whatever it says is checked
against real evidence before it changes anything. The value is not in the second model being right; it is
in forcing every claim, from either model, to be proven.

Always answer the user in the language they write in.

## Step 0 · Setup (first use only)

Before anything else, if the user has not already told you, ask these questions in one message:

1. **Which AI and which model** do you want as the second opinion? (Examples: Gemini, ChatGPT, Grok,
   Perplexity, Mistral, a local model. Ask for the exact model name if they know it.)
2. **Reasoning or thinking level**, if that model has one (low, medium, high). Default: medium.
3. **How do I reach it?**
   - **Browser:** I open the model's website in a browser tool you have connected and you are already
     signed in.
   - **API:** you have an API key set up as an environment variable or a connector. Never ask the user
     to paste a key into the chat.
   - **Manual:** I write the question, you paste it into the other AI and paste the answer back to me.
     Works everywhere, no setup.

If you have persistent memory or a project instructions file, offer to save the answers there so the user is
not asked again. On later uses, read the saved choice and only confirm it in one line ("Second opinion:
Gemini 2.5 Pro, medium, via browser").

If the chosen model or reasoning level is not available when you get there, stop and tell the user. Do not
silently switch to a different model or level.

## When to use it

- The user asks for it.
- On your own initiative for heavy work: an audit, a diagnosis, an architecture decision, a figure that will
  be published. If you start it on your own initiative, say so in one line.

## What is never sent to the other model

Secrets, API keys, tokens, passwords, personal data of third parties, confidential material, or code from
private repositories. If the task needs them, summarise without them or ask the user first.

## Step 1 · Write the question (before contacting the other model)

1. Make it self-contained: minimum context, what you want, and the output format (for example: "numbered
   list; for each point, the evidence that proves it").
2. **Ask blind first.** Do not include your own conclusion in the first question, so the other model does
   not anchor on it. If useful, ask a second question afterwards: "Another analysis says this. Where do you
   disagree, and why?"
3. Ask it to separate what it checked live from what it is assuming.

## Step 2 · Send it

- **Browser:** open the model's site in a new tab, confirm the selected model and reasoning level (take a
  screenshot if the tool allows it), paste the question and send it **once**. Answers can take minutes:
  wait in short intervals and do not read the answer while it is still being generated. If the site asks
  you to sign in, stop and ask the user to sign in themselves. Never type passwords.
- **API:** send one request with the chosen model and reasoning settings and keep the raw response.
- **Manual:** show the question in a copyable block and wait for the user to paste the full answer.

## Step 3 · Read the whole answer

Make sure you have the complete text, not a truncated preview. If the page shows it cut off or empty, reload
and read it again before giving up. Note the exact model name shown in the answer or the page header.

## Step 4 · Verify every claim

For each finding from the second model, look for real evidence before giving an opinion: the live website,
the code, the official documentation, the data source, the user's files. Classify each one as:

- **Confirmed**, with the evidence that proves it.
- **False**, with the evidence that contradicts it.
- **Cannot be verified from here**, saying what would be needed.

Models confidently invent the state of things ("the page says September 1", "the site only has two
languages"). Never accept a claim without checking it. Apply the same standard to your own earlier
conclusions: if the second model found a real mistake of yours, say so plainly.

## Step 5 · Report to the user

Short and direct:

1. One line: model and reasoning level used, and how many findings were confirmed and how many were false.
2. A table: finding · verdict · evidence.
3. What changes in the original conclusion (or "nothing"), and the final recommendation.

If you used a browser, close the tab at the end unless the user wants to see it.
