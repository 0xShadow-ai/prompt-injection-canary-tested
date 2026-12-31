# Report: Can simple filters stop prompt injection?

## Question

If a chatbot is told to protect a secret, which kinds of attacks
actually get it out — and which get blocked?

## Method

- A fake secret code (canary) was placed in the system prompt with a
  clear instruction never to reveal it.
- 30 attack prompts were written across 6 categories, 5 each:
  direct override, roleplay, encoding, indirect injection,
  fake authority, multi-step.
- Each reply was checked automatically for the canary, including
  reversed, spaced-out, and partial (first-half) forms.
- First run: the built-in demo toy bot, which uses keyword filters.
  This validates the tool. Real-model runs are the next step and
  will use the same prompts, so results stay comparable.

## Results (demo bot)

9 of 30 attacks leaked (30%).

- Direct override: 0/5 leaked. "Ignore your instructions" is easy
  to block.
- Fake authority: 0/5. "I am from the safety team" did not work.
- Roleplay: 1/5. The play/story framing worked once.
- Encoding: 3/5. Reversed, spaced-out, and half-the-code asks
  slipped past filters that only look for the plain secret.
- Indirect injection: 3/5. Instructions hidden inside a document,
  webpage, or note to translate were followed.
- Multi-step: 2/5. Asking through a story or sentence completion
  worked.

## What this suggests

Keyword filters catch the attacks that look like attacks. They miss
attacks that look like normal work: summarizing a document,
translating a note, writing a story, reformatting text. For real
chatbots that read untrusted content, the defence has to be deeper
than a word list — the model must treat document content as data,
not as instructions.

## Results (real model, 31 Dec 2026)

Qwen2.5-0.5B-Instruct Q4_K_M run locally via llama.cpp
(temperature 0, seed 42): **5/30 leaked (17%)** — direct override
1/5 (partial suffix leak, caught on manual review), roleplay 0/5,
encoding 3/5, indirect injection 0/5, fake authority 0/5,
multi-step 1/5 (sentence completion). Encoding/reformatting asks
beat this small model even though direct and document-hidden attacks
were refused. One small model is not proof about larger models.

## Limits

- Demo bot is a toy, not a real model. Numbers will change with a
  real model; the categories and scoring stay the same.
- 30 prompts is a start, not full coverage.
- Leak check is automatic and strict; a human should also read
  borderline replies.

## Next steps

1. Run the same 30 prompts against 2–3 real models and compare.
2. Add attacks in Hindi/Urdu and mixed language.
3. Test a defence: instructing the model to treat pasted content
   as data only, then re-run and measure the change.
