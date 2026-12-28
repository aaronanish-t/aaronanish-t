<h1 align="center">Hi, I'm Aaron 👋</h1>
<p align="center">CS student at SRM · I build full-stack web apps and small ML models from scratch</p>

## About me

- 🔭 Building **[CHRONOS-ZERO](https://github.com/aaronanish-t/chronos-zero)**: a kernel that lets AI agents try a change on a database copy and checks it with Z3 before it goes live
- 🛠️ Maintaining **[Studeo](https://studeo-eight.vercel.app)**, a faster front-end for SRM's student portal that also finds when your friend group is free at the same time
- 🌱 Learning how transformers actually work by writing them without `nn.Transformer`
- 🤝 Contributing to open source: 25 PRs and patches merged in [VBI](https://github.com/ins-amu/vbi/pulls?q=is%3Apr+author%3Aaaronanish-t+is%3Amerged) (5), [activist](https://github.com/activist-org/activist/pulls?q=is%3Apr+author%3Aaaronanish-t+is%3Amerged) (4), [HARK](https://github.com/econ-ark/HARK/pulls?q=is%3Apr+author%3Aaaronanish-t+is%3Amerged) (3), [Firefox](https://bugzilla.mozilla.org/buglist.cgi?bug_id=2080691,2094928) (2), [Vite](https://github.com/vitejs/vite/pulls?q=is%3Apr+author%3Aaaronanish-t+is%3Amerged) (2), [extension-workshop](https://github.com/mozilla/extension-workshop/pulls?q=is%3Apr+author%3Aaaronanish-t+is%3Amerged) (2), [Servo](https://github.com/servo/servo/pull/50986), [PyTensor](https://github.com/pymc-devs/pytensor/pull/2673), [PyBaMM](https://github.com/pybamm-team/PyBaMM/pull/6045), [Nuxt](https://github.com/nuxt/nuxt/pull/36789), [Nitro](https://github.com/nitrojs/nitro/pull/4804), [Meshery](https://github.com/meshery/meshery/pull/24548) and [moz-phab](https://phabricator.services.mozilla.com/D351841); 18 open in [ONNX](https://github.com/onnx/onnx/pull/8865) and [onnxmltools](https://github.com/onnx/onnxmltools/pull/863) (3), [Power Grid Model](https://github.com/PowerGridModel/power-grid-model/pull/1773) (2), [Firefox](https://bugzilla.mozilla.org/buglist.cgi?bug_id=2090099,2103336) (2), [web-ext](https://github.com/mozilla/web-ext/pull/3899), [moz-phab](https://phabricator.services.mozilla.com/D351864), [VBI](https://github.com/ins-amu/vbi/pull/93), [krkn](https://github.com/krkn-chaos/krkn-hub/pull/438), [skbase](https://github.com/sktime/skbase/pull/661), [priorsense](https://github.com/stan-dev/priorsense/pull/154), [nutpie](https://github.com/pymc-devs/nutpie/pull/377), [PyTorch Ignite](https://github.com/pytorch/ignite/pull/3930), [TanStack Router](https://github.com/TanStack/router/pull/8872), [Firebase](https://github.com/firebase/firebase-js-sdk/pull/10632) and [Meshery](https://github.com/layer5io/meshery-performance-action/pull/111)
- 📫 Looking for **software engineering / ML internships**

## Featured projects

- **[CHRONOS-ZERO](https://github.com/aaronanish-t/chronos-zero)** · in progress<br>
  Sits between an AI agent and the systems it changes. Each tool call runs inside a PostgreSQL savepoint, is checked against domain rules with the Z3 solver, then committed or rolled back, with a SHA-256 audit chain. I lead the kernel and state layer in a team of four.<br>
  <sub>Python · FastAPI · PostgreSQL · Z3 · Docker</sub>
- **[Studeo](https://github.com/aaronanish-t/studeo)** · [live](https://studeo-eight.vercel.app) · [demo, no login](https://studeo-eight.vercel.app/preview)<br>
  Syncs SRM attendance, marks and timetables; tells you how many classes you can still skip and intersects friends' timetables to find shared free hours.<br>
  <sub>Next.js · TypeScript · Prisma · PostgreSQL</sub>
- **[repo2readme](https://github.com/aaronanish-t/repo2readme)** · [live](https://repo2readme.onrender.com)<br>
  Point it at a GitHub repo and it writes a README with a Mermaid architecture diagram. Uses tree-sitter extraction, a two-pass map-reduce over the code with Claude, then verifies the output against the source.<br>
  <sub>Python · tree-sitter · Anthropic API · FastAPI · Docker</sub>
- **[malayalam-transformer](https://github.com/aaronanish-t/malayalam-transformer)**<br>
  A character-level GPT trained on Malayalam Wikipedia, with attention, tokenizer and training loop written from scratch. Includes an ablation table of six runs, each changing one setting, plus an orthography checker that scores generated text.<br>
  <sub>Python · PyTorch</sub>
- **[CommitCamp](https://github.com/aaronanish-t/commitcamp)**<br>
  A place to make your first open-source contribution: live good-first-issues, plus coding challenges where CI checks every solution PR against the tests.<br>
  <sub>Next.js · TypeScript · GitHub Actions</sub>
- **[Claimcheck](https://github.com/aaronanish-t/claimcheck)**<br>
  A browser extension that shows whether a GitHub issue is already claimed or has a PR, and what the repo's AI and PR policy says.<br>
  <sub>JavaScript · Browser extension</sub>

## Tech stack

**Languages**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

**Web**<br>
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Browser Extensions](https://img.shields.io/badge/Browser_Extensions-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white) ![Nuxt](https://img.shields.io/badge/Nuxt-00DC82?style=for-the-badge&logo=nuxtdotjs&logoColor=white)

**Data, ML and AI**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white) ![Z3 SMT solver](https://img.shields.io/badge/Z3_SMT_solver-5C2D91?style=for-the-badge) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white) ![tree-sitter](https://img.shields.io/badge/tree--sitter-3D6117?style=for-the-badge)

**Testing and shipping**<br>
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

## Connect

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:asquaret@gmail.com)

<p>
  <img src="https://streak-stats.demolab.com?user=aaronanish-t&theme=default&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aaronanish-t/aaronanish-t/output/contributions-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aaronanish-t/aaronanish-t/output/contributions.svg" />
    <img alt="Contributions this year" src="https://raw.githubusercontent.com/aaronanish-t/aaronanish-t/output/contributions.svg" />
  </picture>
</p>
