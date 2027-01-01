<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Mohamed Akram Bachta, software engineer: AI, backend, web and mobile">
</picture>

I build AI features that work in real applications, from the model to the screen. I also measure how well they work and say where they fail. Trained at ESPRIT, based in Tunisia.

[![Connect on LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/akram-bachta-6b546a227/)

## Selected work

*Click a project to see how it works.*

<details open>
<summary><b>DocuPilot</b>: ask your documents a question, get an answer with its source</summary>
<br>

It runs fully on a laptop, and says "not found" instead of guessing.

<a href="https://github.com/iiakremii/docupilot/blob/main/docs/demo.mp4"><img src="assets/docupilot.gif" alt="DocuPilot demo: add a file, ask a question, get the answer with its source" width="800"></a>

```mermaid
flowchart LR
  Q(["Question"]) --> S["Search<br/>words and meaning"]
  S --> R["Rank<br/>best passages"]
  R --> C{"Is the answer there?"}
  C -->|yes| A["Answer<br/>with its source"]
  C -->|no| N["Not found"]
```

| My tests | Result |
|---|---|
| Questions the documents cannot answer, correctly refused | 10 of 10 |
| Answerable questions that cite a correct document | 33 of 40 |
| Count, search and calculation questions, exact value | 6 of 6 |

**Built with** TypeScript, Next.js, LangGraph, Go, SQLite and Ollama · **[Watch the demo](https://github.com/iiakremii/docupilot/blob/main/docs/demo.mp4)** · **[See the code](https://github.com/iiakremii/docupilot)**

</details>

<details>
<summary><b>Emotion detection for call centers</b>: find the calls a supervisor should hear</summary>
<br>

My final-year engineering project, hosted by 3S. It analyses Tunisian phone calls on a 4 GB graphics card and shows the results in a web dashboard.

- Flags the calls worth reviewing with **80% accuracy**, across 36 real calls
- Agreement with human labels: **0.47**, where two people agree at 0.62 (Cohen's kappa)
- Main finding: the emotion is in the **voice**, not in the words

**Built with** Python, PyTorch, FastAPI, React and PostgreSQL · **[Watch the demo](https://github.com/iiakremii/call-center-emotion-detection/blob/main/docs/demo.mp4)** · **[See the code](https://github.com/iiakremii/call-center-emotion-detection)**, without the customer data

</details>

<details>
<summary><b>Wingman</b>: a travel planner built by a team</summary>
<br>

I built the travel budget tracker. You photograph a receipt, and AI turns it into an expense.

```mermaid
flowchart LR
  P["Photo of a receipt"] --> G["Gemini reads it"]
  G --> U["You check it"]
  U --> E["Saved in your budget"]
```

**Built with** Next.js, React, MongoDB and Gemini · **[See the code](https://github.com/Emna147/wingman)**

</details>

<details>
<summary><b>Eejar</b>: find a tenant by swiping</summary>
<br>

A mobile app prototype in French for landlords in Tunisia: swipe on tenant profiles, publish a property in five steps and follow your matches.

**Built with** Flutter · **[Watch the demo](https://github.com/iiakremii/swiping-eejar-clean/blob/main/docs/demo.mp4)** · **[See the code](https://github.com/iiakremii/swiping-eejar-clean)**

</details>

<details>
<summary><b>My Assistant</b>: a daily-life companion app built by a team</summary>
<br>

A mobile app to plan tasks, split them into steps and talk to an AI assistant that can also see through the camera.

<a href="https://github.com/iiakremii/iiakremii/blob/main/assets/my-assistant.mp4"><img src="assets/my-assistant.gif" alt="My Assistant demo: chat with an AI character, camera call and task planning" width="560"></a>

**Built with** Flutter, NestJS and Gemini · **[Watch the demo](https://github.com/iiakremii/iiakremii/blob/main/assets/my-assistant.mp4)**

</details>

<details>
<summary><b>NestJS Auth API</b>: accounts, sessions and permissions</summary>
<br>

Renewable sessions, password reset by email and permissions for each role.

**Built with** NestJS, TypeScript and MongoDB · **[See the code](https://github.com/iiakremii/nestjs-auth-apis)**

</details>

## Tools I use

| Area | Tools |
|---|---|
| **AI** | Python, PyTorch, LangGraph, retrieval (RAG), local language models |
| **Backend** | TypeScript, NestJS, FastAPI, PostgreSQL, MongoDB |
| **Web and mobile** | React, Next.js, Flutter |
