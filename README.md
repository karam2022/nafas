<p align="center">
  <img src="nafas-header.svg" alt="Nafas | نَفَس" width="800">
</p>

<p align="center">
  <em>A voice capture framework for AI-assisted writing.<br>Two files. One makes the AI learn how you write. The other checks if it actually did.</em>
</p>

<p align="center">
  English · <a href="README-ar.md">العربية</a>
</p>

<p align="center">
  <a href="#whats-in-the-box">What's Inside</a> · <a href="#quick-start">Quick Start</a> · <a href="#the-8-angles">The 8 Angles</a> · <a href="#install">Install</a> · <a href="#why-this-exists">Why</a>
</p>

<br>

Built for writers who use AI but don't want to sound like it. Built especially for Arabic speakers moving between languages, dialects, and registers that AI flattens into generic English.

<br>

---

<br>

## What's in the box

**`nafas.md`** — The voice framework.

A guided process for collecting your writing samples, identifying your patterns, and building a voice reference file that any AI can use as context. Covers rhythm, metaphor domains, emotional register, opening/closing patterns, code-switching, and a kill list of 100+ AI vocabulary words and structural patterns backed by academic research.

<br>

**`ghirbal.md`** — The sieve.

An 8-angle review protocol modeled on the Damascene star (النجمة الشامية). Pass any AI-generated text through it. Each angle checks a different dimension: voice, rhythm, body, purity, substance, structure, soul, ground. Rates output as **ردّه** (send it back), **قريب** (close), or **تمام** (ships).

<br>

---

<br>

## Quick start

**Step 1: Build your nafas.**
Open `nafas.md`. Follow the prompts. Collect 5,000+ words of your actual writing (emails, posts, WhatsApp messages, articles). Fill in every section. Save the result.

**Step 2: Write something.**
Give your AI the completed nafas file as context. Ask it to draft whatever you need.

**Step 3: Run the ghirbal.**
Pass the draft through `ghirbal.md`. The 8 angles will catch what's off. Fix it, run again. 3 passes max.

<br>

---

<br>

## The 8 angles

<p align="center"><em>النجمة الشامية — The Damascene Star</em></p>

<br>

<table align="center">
  <thead>
    <tr>
      <th align="center">#</th>
      <th align="center">العربية</th>
      <th align="center">English</th>
      <th align="left">What it checks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td align="center"><strong>الصوت</strong></td>
      <td align="center">Voice</td>
      <td>Does it sound like the person?</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td align="center"><strong>الإيقاع</strong></td>
      <td align="center">Rhythm</td>
      <td>Alive or metronomic?</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td align="center"><strong>الجسد</strong></td>
      <td align="center">Body</td>
      <td>Grounded or floating?</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td align="center"><strong>النقاء</strong></td>
      <td align="center">Purity</td>
      <td>Clean of AI contamination?</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td align="center"><strong>المادة</strong></td>
      <td align="center">Substance</td>
      <td>Does it actually say something?</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td align="center"><strong>البنية</strong></td>
      <td align="center">Structure</td>
      <td>Does the architecture feel human?</td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td align="center"><strong>الروح</strong></td>
      <td align="center">Soul</td>
      <td>Is there a human in this text?</td>
    </tr>
    <tr>
      <td align="center">8</td>
      <td align="center"><strong>الأرض</strong></td>
      <td align="center">Ground</td>
      <td>Rooted in lived experience?</td>
    </tr>
  </tbody>
</table>

<br>

---

<br>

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

<br>

---

<br>

## Why this exists

AI writes like a committee. Correct, balanced, and empty. It avoids risk, hedges every claim, and produces text that could have been written by anyone about anything. The voice disappears.

For Arabic speakers, the problem is worse. AI flattens diglossia (the spectrum between dialect and fusha), drops code-switching patterns that carry identity, and strips out the oral tradition rhythms that shape how many of us actually write.

Nafas and the ghirbal are tools for pushing back. Build your voice reference. Then hold the AI accountable to it.

<br>

---

<br>

## Research behind the kill list

The banned vocabulary and structural patterns are backed by peer-reviewed research and large-scale corpus analysis:

- Words flagged as 16x-182x overrepresented in AI text vs human writing (GPTZero, 3.3M text corpus)
- Vocabulary spikes of 59-137% in post-ChatGPT scientific papers (Gray, Nature 2024)
- Trigram patterns up to 85,000x overrepresented (Paech et al., ICLR 2026)
- Syntactic template repetition analysis (Northeastern University, 2024)
- Burstiness and perplexity benchmarks from GPTZero and Originality.ai
- Wikipedia's "Signs of AI Writing" guide (15,000 words, maintained by WikiProject AI Cleanup)
- Stylometric analysis confirming AI cannot fully replicate human writing variability (University College Cork, 2025)

<br>

---

<br>

## Contributing

If you've found AI vocabulary words, phrase patterns, or structural tells that aren't in the kill list, open a PR. Include the source and the overrepresentation data if you have it.

If you've built a nafas file for a language other than Arabic or English and want to share the language-specific guidance, that's welcome too.

<br>

---

<br>

## Built with نَفَس

If nafas shapes how your project writes, you can add this badge to your README:

```markdown
[![Built with نَفَس](https://img.shields.io/badge/built_with-نَفَس-D4A373?style=flat-square)](https://github.com/karam2022/nafas)
```

[![Built with نَفَس](https://img.shields.io/badge/built_with-نَفَس-D4A373?style=flat-square)](https://github.com/karam2022/nafas)

<br>

---

<br>

## License

MIT

<br>

<p align="center"><em>The goal is not perfect text. The goal is text that breathes.</em></p>
