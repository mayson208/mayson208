<div align="center">

# Hi, I'm Mason 👋

**AI & Systems Engineer** · Building Interactive 3D Companions, LLM Security Tools & Full-Stack Apps

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Blender](https://img.shields.io/badge/Blender-E87D0D?style=for-the-badge&logo=blender&logoColor=white)](https://www.blender.org/)
[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Claude API](https://img.shields.io/badge/Claude%20API-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://www.anthropic.com/)

</div>

---

### ⭐ Featured: [JERRY](https://github.com/mayson208/jerry)

**A 3D cat who lives in a penthouse on my desktop and reacts to my real work.**

![JERRY works at his desk while Claude Code researches, then celebrates when it is done](assets/jerry.webp)

When Claude Code starts researching, JERRY sits down and works. When it finishes, he celebrates. In between he reads, plays records and curls up in bed.

- **Real events, not a loop:** Claude Code hooks feed a local server, and a state machine decides what he does, even with several sessions open at once.
- **A rendered look at live speed:** the room is lit in Blender, and JERRY moves through it in live 3D, following the real time of day.
- **Models built by code:** Python scripts build the cat, his clothes and the room props in Blender.
- **A small world to look after:** real work earns play money for his shop, and he has a wardrobe and furniture that moves.
- **Tested:** hundreds of TypeScript and Python tests run on every change.

`TypeScript` · `React` · `Three.js` · `XState` · `Python` · `Blender`

<details>
<summary><b>See the room at four times of day</b></summary>

![The room at noon, in the evening, at night and at Christmas](assets/jerry-hours.webp)

</details>

**[See the code and try him yourself →](https://github.com/mayson208/jerry)** Free to use under the MIT license.

---

### More Projects

| Project | Stack | What It Does |
| :--- | :--- | :--- |
| 🛡️ **[`soc-assistant`](https://github.com/mayson208/soc-assistant)** | Python · Pandas · LLM · `pytest` · CI | Turns raw SSH logs into reviewed security incidents. Rules find the attacks, AI only explains them, and every sentence must cite its log lines. Reduced a public dataset of 655,147 lines to 417 incidents |
| 📊 **[`soc-log-classifier`](https://github.com/mayson208/soc-log-classifier)** | Python · scikit-learn · `pytest` · CI | A full machine learning lifecycle for SSH security logs: dataset checks, leakage-aware splits, evaluation, error analysis and a model registry |
| 🧠 **[`jerry-memory`](https://github.com/mayson208/jerry-memory)** | Python · SQLite · Obsidian · MCP | A long-term memory for AI coding sessions, with a local search engine measured on a hand-labelled question set |
| 🏠 **[`property-evaluator`](https://github.com/mayson208/property-evaluator)** | TypeScript · React · Vite | Property valuation and deal analysis, from comparable sales to mortgage and stress tests |
| 🎮 **[`Game-Ready-Toolkit`](https://github.com/mayson208/Game-Ready-Toolkit)** | Java | A Windows app that prepares a PC for gaming with per-game profiles, and can undo every change |

---

### Engineering Principles

- **Deterministic core, AI where it adds leverage** — use rules, schemas, and tests to keep LLM outputs grounded and verifiable.
- **Ship complete tools** — clean UX, `.env.example`, automated tests, and CI from day one.
- **Document decisions** — maintain devlogs, architecture docs, and clear READMEs so every project is easy to run and audit.
