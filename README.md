# Nafas | نَفَس

A voice capture framework for AI-assisted writing. Two files. One makes the AI learn how you write. The other checks if it actually did.

Built for writers who use AI but don't want to sound like it. Built especially for Arabic speakers navigating between languages, dialects, and registers that AI flattens into generic English.

## What's in the box

**`nafas.md`** — The voice framework. A guided process for collecting your writing samples, identifying your patterns, and building a voice reference file that any AI can use as context. Covers rhythm, metaphor domains, emotional register, opening/closing patterns, code-switching, and a kill list of 100+ AI vocabulary words and structural patterns backed by academic research.

**`ghirbal.md`** — The sieve. An 8-angle review protocol modeled on the Damascene star (النجمة الشامية). Pass any AI-generated text through it. Each angle checks a different dimension: voice, rhythm, body, purity, substance, structure, soul, ground. Rates output as ردّه (send it back), قريب (close), or تمام (ships).

## Install

### Claude Code

Copy both files into your commands directory:

```bash
cp nafas.md ~/.claude/commands/nafas.md
cp ghirbal.md ~/.claude/commands/ghirbal.md
```

Then invoke with `/nafas` to build your voice file, `/ghirbal` to review output.

For the voice file itself, once you've built it using the nafas framework, save it where it loads automatically as context:

```bash
cp my-nafas.md ~/.claude/rules/common/my-nafas.md
```

### ChatGPT / Custom GPTs

Paste the contents of `nafas.md` into a custom GPT's instructions, or upload both files as knowledge files. Use "Run the ghirbal on this" as a prompt to trigger the review.

### Any other LLM

Both files work as system prompts or context files. Feed your completed nafas file as persistent context. Run the ghirbal as a separate review pass (ideally a separate agent or conversation, so it grades independently).

## Quick start

**Step 1: Build your nafas.** Open `nafas.md`. Follow the prompts. Collect 5,000+ words of your actual writing (emails, posts, WhatsApp messages, articles). Fill in every section. Save the result.

**Step 2: Write something.** Give your AI the completed nafas file as context. Ask it to draft whatever you need.

**Step 3: Run the ghirbal.** Pass the draft through `ghirbal.md`. The 8 angles will catch what's off. Fix it, run again. 3 passes max.

## The 8 angles

| # | Arabic | English | What it checks |
|---|--------|---------|---------------|
| 1 | الصوت | Voice | Does it sound like the person? |
| 2 | الإيقاع | Rhythm | Alive or metronomic? |
| 3 | الجسد | Body | Grounded or floating? |
| 4 | النقاء | Purity | Clean of AI contamination? |
| 5 | المادة | Substance | Does it actually say something? |
| 6 | البنية | Structure | Does the architecture feel human? |
| 7 | الروح | Soul | Is there a human in this text? |
| 8 | الأرض | Ground | Rooted in lived experience? |

## Why this exists

AI writes like a committee. Correct, balanced, and empty. It avoids risk, hedges every claim, and produces text that could have been written by anyone about anything. The voice disappears.

For Arabic speakers, the problem is worse. AI flattens diglossia (the spectrum between dialect and fusha), drops code-switching patterns that carry identity, and strips out the oral tradition rhythms that shape how many of us actually write.

Nafas and the ghirbal are tools for pushing back. Build your voice reference. Then hold the AI accountable to it.

## Research behind the kill list

The banned vocabulary and structural patterns are backed by peer-reviewed research and large-scale corpus analysis:

- Words flagged as 16x-182x overrepresented in AI text vs human writing (GPTZero, 3.3M text corpus)
- Vocabulary spikes of 59-137% in post-ChatGPT scientific papers (Gray, Nature 2024)
- Trigram patterns up to 85,000x overrepresented (Paech et al., ICLR 2026)
- Syntactic template repetition analysis (Northeastern University, 2024)
- Burstiness and perplexity benchmarks from GPTZero and Originality.ai
- Wikipedia's "Signs of AI Writing" guide (15,000 words, maintained by WikiProject AI Cleanup)
- Stylometric analysis confirming AI cannot fully replicate human writing variability (University College Cork, 2025)

## Contributing

If you've found AI vocabulary words, phrase patterns, or structural tells that aren't in the kill list, open a PR. Include the source and the overrepresentation data if you have it.

If you've built a nafas file for a language other than Arabic or English and want to share the language-specific guidance, that's welcome too.

## License

MIT

---

*The goal is not perfect text. The goal is text that breathes.*
