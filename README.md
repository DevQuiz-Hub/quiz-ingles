# quiz-ingles 🧠

Interactive self-assessment test engine for English (Units 1 and 2 — Early Childhood Education / Optional English).

This repository contains an original self-assessment platform and curated question set created by the repository owner with AI-assisted content generation, validation and refinement workflows.

Part of the DevQuiz-Hub ecosystem.

## 📚 Core Topics Covered

* **Tests Units 1 and 2:**
  * Passive voice across tenses and modals: Present Simple Passive, Past Simple Passive, Present Continuous Passive, Past Continuous Passive, Past Perfect Passive, future passive with *will*, and modal passive constructions (*must be kept*, *may be given*, *can't be returned*, *should be finished*).
  * Conditional sentences and clauses: First Conditional (*If + Present Simple, will + infinitive*, *will be able to*), imperative + *if* clause, *unless* (`if... not`), Second Conditional (*If + Past Simple, would + infinitive*), and Third Conditional (*If + Past Perfect, would/wouldn't/could have + past participle*).
  * Verb collocations, phrasal verbs, and expressions: *make* vs. *do* (*make a mistake*, *make an effort*, *make plans*, *do homework*, *do research*, *do sport*), *put on*, *can't help + -ing* (*snapping my fingers*), and classroom/body expressions (*nod your head*, *thumbs up*, *clap your hands*).
  * Adjectives ending in *-ed* vs. *-ing* (*relaxed/relaxing*, *boring/bored*, *confused/confusing*, *depressed/depressing*) and British vs. American English vocabulary (*nappy* vs. *diaper*, *pacifier* vs. *dummy*, *queue up* vs. *stand in line*, *closet* vs. *wardrobe*, *garden* vs. *yard*)[cite: 5].

## 🛠️ Data Contract & Logic

This repository implements the standardized architecture of the organization:

* `ingles_questions.json`: Holds the structured question schema (`settings`, `questions` with `single_choice` format, explanatory justifications, and `meta` tags)[cite: 5].
* `quiz.js`: Core asynchronous engine handling in-place shuffling, dynamic data fetching, and client-side state management.
* `index.html`: Zero-dependency SPA frontend built with responsive modern CSS variables.

## 🚀 Live Demo

🔗 https://devquiz-hub.github.io/quiz-ingles/
