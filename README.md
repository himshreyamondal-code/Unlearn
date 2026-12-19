<div align="center">

# 🧠 Unlearn

### Don't just fix the answer. Find the idea that produced it.

![ConstructEd 2026](https://img.shields.io/badge/ConstructEd-2026-2446a8)
![Track](https://img.shields.io/badge/Track-Understand%20%26%20Diagnose-1f7a4d)
![No backend](https://img.shields.io/badge/Backend-none-14213d)
![Built with](https://img.shields.io/badge/Built%20with-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-c8372d)

[**Live demo**](https://himshreyamondal-code.github.io/Unlearn/) · [**Demo video**](https://youtu.be/_frK3JeptgI?si=H2TTTMGh8_TtQZGR) · [**Dev Post**](https://devpost.com/software/unlearn-find-the-idea-behind-the-wrong-answer)

![Unlearn thumbnail](docs/thumbnail.jpeg)

</div>

---

## The problem

Most practice tools say *wrong* and show the solution. The idea that caused the mistake, like "spontaneous means fast", is never named. It comes back in the next unit, and the teacher only ever sees the score.

> Some mistakes which I make is mixing up ΔG and reaction speed.

Students can pass a test and still not understand. **Unlearn goes after the wrong idea, not just the wrong answer.**

## What Unlearn does

1. **Answer and say how sure you are.** Choose *Sure* or *Guessing*.
2. **Get the idea, not the solution.** A wrong answer is mapped to a named misconception and a single probing question.
3. **Retry.** If you fix it yourself, it counts as **fixed**. A lucky guess is flagged as unproven.
4. **See your concept map.** A prerequisite graph shows where your understanding is solid or shaky.
5. **Retest your weak spots.** One tap replays only the questions you got wrong.
6. **Class view for teachers.** Paste students' share codes to see the class's top misconceptions. No server and no accounts.

### Example

| | |
|---|---|
| **Question** | A reaction has ΔG < 0 at 298 K. What can you conclude? |
| **Student picks** | "It will happen quickly" |
| **Unlearn names the idea** | *Spontaneous means fast* |
| **Unlearn asks** | "Diamond turning into graphite has ΔG < 0. Why is a diamond still sparkling after a million years?" |
| **Student retries and fixes it** | ✅ Counted as *fixed* |

## Why it works

Mistakes made with high confidence are the ones most likely to be corrected once a student sees why they were wrong (the *hypercorrection effect*, Butterfield and Metcalfe, 2001). That is why Unlearn asks how sure you are, and why it asks a question before it gives an answer.

## Features

| Feature | What it gives you |
|---|---|
| Confidence check | Separates blind spots (sure but wrong) from guesses |
| Misconception probes | A Socratic question instead of the answer |
| Concept map | Prerequisite arrows show which weak idea is holding back another |
| Retest weak spots | Practice on only what you missed |
| Share code and Class view | Teacher dashboard with no backend |
| Sample student and sample class | One-tap demo for reviewers (clearly labelled demo data) |

## Question bank

**9 questions and 25 hand-labelled misconceptions** across thermodynamics, mechanics, electrochemistry, polymers, organic chemistry and electronics. Each wrong option points to one misconception and one probe.

## Tech

- Single-file web app: **HTML, CSS and vanilla JavaScript**
- Concept map drawn with **SVG** from a prerequisite graph
- Progress stored in the browser (`localStorage`)
- Share codes hold only misconception counts, with no personal data
- No backend, no accounts, no tracking

## Run it locally

```bash
git clone https://github.com/himshreyamondal-code/unlearn.git
cd unlearn
# open index.html in any browser
```

## Add your own questions

All content sits at the top of the script in `index.html`.

```js
// 1. Name the misconception and write its probe
M.speed = { n: "Spontaneous means fast", p: "Why is a diamond still sparkling?" };

// 2. Add a question. 0 marks the correct option, a key marks a misconception
Q.push({
  t: "Thermodynamics",
  q: "A reaction has ΔG < 0. What can you conclude?",
  o: [["It will happen quickly", "speed"], ["It is spontaneous, rate unknown", 0]],
  c: 1,
  e: "ΔG < 0 says the process is allowed. Speed is kinetics."
});

// 3. Link it to a concept node in N and QN so it appears on the map
```

## Evaluation

> - Tested with **6 classmates** on **19.12.2026**
- **1** wrong ideas surfaced, **2** fixed on the retry, **3** correct answers flagged as guesses
- Student feedback: "It helped me understand why my answer was wrong instead of just showing me the correct answer." · "The concept map makes it easier to identify which topics I need to improve."
- What did not work: The pilot was small, with only three classmates, so the results are preliminary. The current version also relies on predefined multiple-choice misconceptions rather than analysing students' own written explanations.

## Limitations

- Multiple-choice only: the app can't yet read typed reasoning.
- The question bank is small and hand-written.
- Progress is stored per browser, so clearing the browser clears it.
- Class view needs students to share a code by hand.

## Roadmap

- [ ] LLM classifier for free-text reasoning (draft prompt in `classifier_prompt.md`)
- [ ] Spaced re-testing of fixed ideas over days
- [ ] Shared teacher dashboard
- [ ] More subjects, plus Hindi and Bengali

## AI use disclosure

Built with help from **Claude (Anthropic)** for code, question wording and writing. I chose the topics and misconceptions from my own coursework and reviewed every label and probe myself.

## Author

**Himshreya Mondal**, B.Tech CSE student. Built for **ConstructEd 2026**.

---

<div align="center">

*A wrong answer is not a failure. It is the clearest view you will get of how someone is thinking.*

</div>
