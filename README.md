<p align="center">
  <img src="nafas-header.svg" alt="Nafas | نَفَس" width="800">
</p>

<p align="center">
  <em>Three files. One teaches AI how you write. One keeps the words yours. One checks the result.</em>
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

A guided process for collecting your writing samples and identifying your patterns. Covers rhythm, metaphor, emotional register, code-switching. Includes a kill list of 100+ AI vocabulary words backed by academic research.

<br>

**`baydar.md`** — The threshing floor.

A bank of your own sentences and a way to build a piece from them: you answer a few questions, the AI arranges your answers and adds as little as it can. We added it after a test showed that AI text written from a voice file still reads as AI, and text made of the writer's own sentences doesn't. The test is in the file.

<br>

**`ghirbal.md`** — The sieve.

An 8-angle review protocol modeled on the Damascene star (النجمة الشامية). Pass any AI-generated text through it. Each angle checks a different dimension: voice, rhythm, body, purity, substance, structure, soul, ground. Rates output as **ردّه** (send it back), **قريب** (close), or **تمام** (ships).

<br>

---

<br>

## Quick start

**Step 1: Build your nafas.**
Open `nafas.md`. Follow the prompts. Collect 5,000+ words of your actual writing (emails, posts, WhatsApp messages, articles). Fill in every section. Save the result.

**Step 2: Bring your own grain.**
Open `baydar.md`. Have your AI ask you a few questions about the piece and answer them the way you'd text a friend. Give it the completed nafas file and your answers, and ask it to arrange them. It orders and cuts. It doesn't write for you.

**Step 3: Run the ghirbal.**
Pass the draft through `ghirbal.md`. It first asks whose sentences these are, then the 8 angles catch what's off. Fix it, run again. 3 passes max.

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

Copy the three files into your commands directory:

```bash
cp nafas.md ~/.claude/commands/nafas.md
cp baydar.md ~/.claude/commands/baydar.md
cp ghirbal.md ~/.claude/commands/ghirbal.md
```

Then invoke with `/nafas` to build your voice file, `/baydar` to assemble a piece from your own words, `/ghirbal` to review output.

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

AI writes like a committee. Technically correct and completely empty. It avoids risk, hedges every claim, and produces text that could have been written by anyone about anything. The voice disappears.

For Arabic speakers, the problem is worse. AI flattens diglossia (the spectrum between dialect and fusha), drops code-switching patterns that carry identity, and strips out the oral tradition rhythms that shape how many of us actually write.

Nafas and the ghirbal are tools for pushing back. Build your voice reference. Then hold the AI accountable to it.

<br>

---

<br>

## What this does and doesn't do

A voice file and a kill list make AI text better. They don't make it pass as yours. In our own test (Pangram 4.1, 3 December 2026, one run each, English), a draft the AI wrote in the writer's style scored 95 to 100% AI, and a piece assembled from the writer's own sentences scored 100% human. Details and limits are in `baydar.md`. Arabic is untested.

If a form asks you to state the work is yours alone or made without AI, write it alone.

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

## Standing on

This work didn't come from nowhere. The kill list, the detection heuristics, and the structural patterns all build on research and tools that other people made public:

**[Antislop](https://github.com/sam-paech/antislop-sampler)** by Sam Paech — the deepest slop analysis I've seen. Trigram patterns overrepresented up to 85,000x in AI text. The antislop sampler catches patterns at generation time; we catch them at review time. Same enemy, different angle.

**[EQ-Bench Creative Writing Bench](https://github.com/EQ-bench/creative-writing-bench)** and the **[Slop Score](https://eqbench.com/slop-score.html)** — the methodology for weighting diagnostic patterns. Their finding that "not just X but Y" carries 25% diagnostic value is why we treat it as fatal.

**[GPTZero](https://gptzero.me)** — the burstiness and perplexity research, and the 3.3M text corpus that gave us the overrepresentation multipliers. When we say "delve" is 50x overrepresented, that number comes from their work.

**[Wikipedia: Signs of AI Writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)** — a 15,000-word community guide maintained by [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup). Volunteer editors cleaning AI contamination out of an encyclopedia, one article at a time. They wrote the field guide.

**Andrew Gray** — ["Chatbot Influence on Scientific Writing"](https://doi.org/10.1038/s41598-024-64414-7) (Nature, 2024). The paper that proved "meticulous," "commendable," and "intricate" spiked 59-137% in scientific literature after ChatGPT.

**[Justin Blackman](https://justinblackman.com/voiceguides/)** — Brand Ventriloquism. A professional ghostwriter who figured out that the most useful question you can ask a client is "mark every word you'd never say." The negative list in nafas comes from that insight.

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
