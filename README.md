<div align="center">

<img src="https://i.pinimg.com/originals/f0/f0/d9/f0f0d932d6e39c7af5aa305cbd8da735.gif" width="150" alt="pixel art animation"/>

# Pierre Raffalli

**Incoming AI Builder @ Salesforce (January 2027) · Data Science @ L'Institut Agro · Co-founder & former CEO of [Hortenia](https://hortenia.com)**<br>
*Production GenAI systems (LLM orchestration, RAG, multi-agent), from live robot demos to an AgTech app with 13K+ installs*

[![Profile views](https://komarev.com/ghpvc/?username=pierridotite&style=flat-square)](https://github.com/pierridotite)
[![Total Stars](https://img.shields.io/github/stars/pierridotite?style=flat-square&affiliations=OWNER&label=Total%20Stars&color=gold)](https://github.com/pierridotite)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin)](https://linkedin.com/in/pierre-raffalli)
[![Email](https://img.shields.io/badge/Email-Contact-red?style=flat-square&logo=gmail)](mailto:praffalli1@gmail.com)

</div>

---

### Quick Focus

* **Building:** an open-source series around [Explore-Compile-Replay](https://github.com/pierridotite/explore-compile-replay): an AI agent explores an app once, and what it did becomes a standard test that reruns in CI with no model. It is applied in [mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) for phone apps and [web-agent-testers](https://github.com/pierridotite/web-agent-testers) for websites.
* **Next:** joining **Salesforce** as an AI Builder in January 2027.
* **Now:** Engineering degree (M.Sc. level), Data Science specialization @ L'Institut Agro, in Rennes until January 2027. Exchange semester in CS & AI @ University of Eastern Finland.
* **Before:** AI & Cloud Engineer @ Capgemini Engineering. Multimodal AI orchestration (Semantic Kernel, Azure OpenAI, RAG), pitched to Group CIO / ExCom.
* **Research interests:** GenAI evaluation, deterministic agent testing, ML systems, compiler-level autodiff, optimization semantics.
* **Based in:** Rennes, France.

---

### Highlights

* Created **[mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)**: AI agents that beta-test mobile apps on 20 phones at once. 4,800+ GitHub stars in its first month.
* Created **[Explore-Compile-Replay](https://github.com/pierridotite/explore-compile-replay)**, the pattern behind it, with version 0.1.0 and a [preprint](https://doi.org/10.5281/zenodo.24565285).
* Co-built a live **LLM cockpit orchestrating humanoid robots** from several vendors, shown at VivaTech 2026.
* Shipped production **RAG microservices** (Python, FAISS), deployed at Nestlé.
* **Kaggle Silver Medal**, March Machine Learning Mania 2026 (top 3%).
* Founded **Hortenia**, an AgTech app with 13,000+ installs and 6,000+ accounts. 1st place at Graine d'Agro 2024.

---

### Featured Projects

#### [mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) [![Stars](https://img.shields.io/github/stars/pierridotite/mobile-agent-testers?style=flat-square)](https://github.com/pierridotite/mobile-agent-testers/stargazers)
> **AI Agents & Mobile QA**<br>
> 20 AI testers on 20 different phones, in parallel, on GitHub's free runners. Each one is a Claude Code agent with its own iOS Simulator or Android emulator and a persona: it uses the app like a new user and writes a bug report with screenshots. 46 distinct bugs found in LocalSend in one run. A tester's path replays with no model, so a bug can become a test (experimental, Android only).<br>
> *Tech: Claude Code, GitHub Actions, Python, Bash, iOS Simulator, Android Emulator.*

#### [web-agent-testers](https://github.com/pierridotite/web-agent-testers) [![Stars](https://img.shields.io/github/stars/pierridotite/web-agent-testers?style=flat-square)](https://github.com/pierridotite/web-agent-testers/stargazers)
> **AI Agents & Web QA**<br>
> The same idea for websites, built with [Antonin Rivron](https://github.com/AntoninR-cmd). Persona testers use a site in desktop and phone browsers, write a report with screenshots, and save each path as a plain Playwright test that replays in CI with no model. A Claude Code plugin and a GitHub Action, version 0.2.0.<br>
> *Tech: TypeScript, Playwright, Claude Code, GitHub Actions.*

#### [Explore-Compile-Replay](https://github.com/pierridotite/explore-compile-replay)
> **Agent Testing & Open Specification**<br>
> The pattern behind both testers. An agent explores your app once; what it did becomes a standard test that reruns in CI with no model. An open trace format with seven laws and a conformance kit. Version 0.1.0, with a [preprint](https://doi.org/10.5281/zenodo.24565285) measured on LocalSend.<br>
> *Tech: TypeScript, Maestro, GitHub Actions.*

#### [reponebula](https://github.com/pierridotite/reponebula)
> **Developer Tools & Discovery**<br>
> A [3D map](https://pierridotite.github.io/reponebula/) of useful repos, agent skills and MCP servers, rebuilt every 3 days from free APIs. Browse it by hand, or let an AI dive into it from the command line or an MCP server to find the tools that fit your project.<br>
> *Tech: Python, three.js, GitHub Actions, MCP.*

---

### Other Projects

#### [stonks-dashboard](https://github.com/pierridotite/stonks-dashboard) [![Stars](https://img.shields.io/github/stars/pierridotite/stonks-dashboard?style=flat-square)](https://github.com/pierridotite/stonks-dashboard/stargazers)
> **Terminal UI & Finance**<br>
> A cyberpunk-style, real-time financial monitor running in the terminal. Visualizes crypto and stock market data with ASCII charts and dynamic coloring. Runs with `npx stonks-dashboard`.<br>
> *Tech: JavaScript / Node.js, TUI.*

#### [NOMA: Neural-Oriented Machine Architecture](https://github.com/pierridotite/NOMA)
> **Research & Systems Programming**<br>
> A research-driven systems language for machine learning where autodiff is a compiler pass and model parameters are explicit, growable memory.<br>
> *Tech: Rust, Compiler Design, Autodiff.*

---

### Tech Stack

**GenAI & Agents:** ![Azure OpenAI](https://img.shields.io/badge/-Azure_OpenAI-412991?style=flat-square&logo=data:image%2Fsvg%2Bxml;base64,PHN2ZyBmaWxsPSIjZmZmZmZmIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJNMjIuMjgxOSA5LjgyMTFhNS45ODQ3IDUuOTg0NyAwIDAgMC0uNTE1Ny00LjkxMDggNi4wNDYyIDYuMDQ2MiAwIDAgMC02LjUwOTgtMi45QTYuMDY1MSA2LjA2NTEgMCAwIDAgNC45ODA3IDQuMTgxOGE1Ljk4NDcgNS45ODQ3IDAgMCAwLTMuOTk3NyAyLjkgNi4wNDYyIDYuMDQ2MiAwIDAgMCAuNzQyNyA3LjA5NjYgNS45OCA1Ljk4IDAgMCAwIC41MTEgNC45MTA3IDYuMDUxIDYuMDUxIDAgMCAwIDYuNTE0NiAyLjkwMDFBNS45ODQ3IDUuOTg0NyAwIDAgMCAxMy4yNTk5IDI0YTYuMDU1NyA2LjA1NTcgMCAwIDAgNS43NzE4LTQuMjA1OCA1Ljk4OTQgNS45ODk0IDAgMCAwIDMuOTk3Ny0yLjkwMDEgNi4wNTU3IDYuMDU1NyAwIDAgMC0uNzQ3NS03LjA3Mjl6bS05LjAyMiAxMi42MDgxYTQuNDc1NSA0LjQ3NTUgMCAwIDEtMi44NzY0LTEuMDQwOGwuMTQxOS0uMDgwNCA0Ljc3ODMtMi43NTgyYS43OTQ4Ljc5NDggMCAwIDAgLjM5MjctLjY4MTN2LTYuNzM2OWwyLjAyIDEuMTY4NmEuMDcxLjA3MSAwIDAgMSAuMDM4LjA1MnY1LjU4MjZhNC41MDQgNC41MDQgMCAwIDEtNC40OTQ1IDQuNDk0NHptLTkuNjYwNy00LjEyNTRhNC40NzA4IDQuNDcwOCAwIDAgMS0uNTM0Ni0zLjAxMzdsLjE0Mi4wODUyIDQuNzgzIDIuNzU4MmEuNzcxMi43NzEyIDAgMCAwIC43ODA2IDBsNS44NDI4LTMuMzY4NXYyLjMzMjRhLjA4MDQuMDgwNCAwIDAgMS0uMDMzMi4wNjE1TDkuNzQgMTkuOTUwMmE0LjQ5OTIgNC40OTkyIDAgMCAxLTYuMTQwOC0xLjY0NjR6TTIuMzQwOCA3Ljg5NTZhNC40ODUgNC40ODUgMCAwIDEgMi4zNjU1LTEuOTcyOFYxMS42YS43NjY0Ljc2NjQgMCAwIDAgLjM4NzkuNjc2NWw1LjgxNDQgMy4zNTQzLTIuMDIwMSAxLjE2ODVhLjA3NTcuMDc1NyAwIDAgMS0uMDcxIDBsLTQuODMwMy0yLjc4NjVBNC41MDQgNC41MDQgMCAwIDEgMi4zNDA4IDcuODcyem0xNi41OTYzIDMuODU1OEwxMy4xMDM4IDguMzY0IDE1LjExOTIgNy4yYS4wNzU3LjA3NTcgMCAwIDEgLjA3MSAwbDQuODMwMyAyLjc5MTNhNC40OTQ0IDQuNDk0NCAwIDAgMS0uNjc2NSA4LjEwNDJ2LTUuNjc3MmEuNzkuNzkgMCAwIDAtLjQwNy0uNjY3em0yLjAxMDctMy4wMjMxbC0uMTQyLS4wODUyLTQuNzczNS0yLjc4MThhLjc3NTkuNzc1OSAwIDAgMC0uNzg1NCAwTDkuNDA5IDkuMjI5N1Y2Ljg5NzRhLjA2NjIuMDY2MiAwIDAgMSAuMDI4NC0uMDYxNWw0LjgzMDMtMi43ODY2YTQuNDk5MiA0LjQ5OTIgMCAwIDEgNi42ODAyIDQuNjZ6TTguMzA2NSAxMi44NjNsLTIuMDItMS4xNjM4YS4wODA0LjA4MDQgMCAwIDEtLjAzOC0uMDU2N1Y2LjA3NDJhNC40OTkyIDQuNDk5MiAwIDAgMSA3LjM3NTctMy40NTM3bC0uMTQyLjA4MDVMOC43MDQgNS40NTlhLjc5NDguNzk0OCAwIDAgMC0uMzkyNy42ODEzem0xLjA5NzYtMi4zNjU0bDIuNjAyLTEuNDk5OCAyLjYwNjkgMS40OTk4djIuOTk5NGwtMi41OTc0IDEuNDk5Ny0yLjYwNjctMS40OTk3WiIvPjwvc3ZnPg%3D%3D) ![Semantic Kernel](https://img.shields.io/badge/-Semantic_Kernel-5C2D91?style=flat-square&logo=data:image%2Fsvg%2Bxml;base64,PHN2ZyBmaWxsPSIjZmZmZmZmIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJNMCAwdjExLjQwOGgxMS40MDhWMHptMTIuNTk0IDB2MTEuNDA4SDI0VjB6TTAgMTIuNTk0VjI0aDExLjQwOFYxMi41OTR6bTEyLjU5NCAwVjI0SDI0VjEyLjU5NHoiLz48L3N2Zz4%3D) ![Claude Code](https://img.shields.io/badge/-Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![FAISS](https://img.shields.io/badge/-FAISS-0467DF?style=flat-square&logo=meta&logoColor=white)<br>
**Languages:** ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white) ![R](https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white)<br>
**Machine Learning:** ![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/-Scikit_Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)<br>
**Cloud & DevOps:** ![Azure](https://img.shields.io/badge/-Azure-0078D4?style=flat-square&logo=data:image%2Fsvg%2Bxml;base64,PHN2ZyBmaWxsPSIjZmZmZmZmIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJNMjIuMzc5IDIzLjM0M2ExLjYyIDEuNjIgMCAwIDAgMS41MzYtMi4xNHYuMDAyTDE3LjM1IDEuNzZBMS42MiAxLjYyIDAgMCAwIDE1LjgxNi42NTdIOC4xODRBMS42MiAxLjYyIDAgMCAwIDYuNjUgMS43NkwuMDg2IDIxLjIwNGExLjYyIDEuNjIgMCAwIDAgMS41MzYgMi4xMzloNC43NDFhMS42MiAxLjYyIDAgMCAwIDEuNTM1LTEuMTAzbC45NzctMi44OTIgNC45NDcgMy42NzVjLjI4LjIwOC42MTguMzIuOTY2LjMybS0zLjA4NC0xMi41MzEgMy42MjQgMTAuNzM5YS41NC41NCAwIDAgMS0uNTEuNzEzdi0uMDAxaC0uMDNhLjU0LjU0IDAgMCAxLS4zMjItLjEwNmwtOS4yODctNi45aDQuODUzbTYuMzEzIDcuMDA2Yy4xMTYtLjMyNi4xMy0uNjk0LjAwNy0xLjA1OEw5Ljc5IDEuNzZhMS43MjIgMS43MjIgMCAwIDAtLjAwNy0uMDJoNi4wMzRhLjU0LjU0IDAgMCAxIC41MTIuMzY2bDYuNTYyIDE5LjQ0NWEuNTQuNTQgMCAwIDEtLjMzOC42ODQiLz48L3N2Zz4%3D) ![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAADAAAAAwCAYAAABXAvmHAAAFY0lEQVR4nOxYbYiUVRQ%2Bs%2FkjyxK1sm0tcEXMVbPSzWxNpy0hoW8LK6g2qAjDIjCifiRY9GEFRSAVC%2FZhZJSkaVqB7bpKZbUVm6vb2nfuVLop2dpGKOPz7D3XPXPnfXWU1ZmROfBw7j3nnnvPue%2F9OPctkyKnMilyKgWQbyoFkG8qBZBvKvoA%2BsUp0ul0BRhxAtCVSCS%2BlKNM8KEK7DSt7oIPX4VtygKDGqARSKO6FdgANABfQLQdmB2035Z29FGMAytU3wWcGaGfAXRrmyuNfA7wG4qtOj7RDFknMNf2kTBGA8D%2BMbpvgN3ASDMLpCcwEw%2BrzTtgM1VeDvkfpr9TwLYbu3ugXyiZASwBm6XVwdDvhOw5lO9T2U6gBegPjAFOVPlEtG1mwX6BvcD7QB0dRoPzgCnAUNQnAD9qu%2FsxyEAtrzD2ScmkmqA%2BRbIpqbxBnR9unF8LjIA8CUwCOMHTgHnAL76D%2FQGgQTdwBfAqYGdOdO09ptXjgalaXhXhTOjwFuVTrRLOjgUbqtVlysebJi8zqMCPJmA%2B0JkVQA600ZSHa4cM9FM5cAALlFfA6bOM%2FhJT9l%2FyTyObLjlQZAAYaAiQVIxWsf0qAyMGH4W2p6s9v9KFRt%2BiZbuMLlX%2BLSbiJxbAORkpldehn3XA5ZJrAGhcDryJIj%2BR3%2F2bIOMAS2L6sPvgYuUXKG%2BHU5zVpogAksqXB%2F3dZcpsvxrj7wBeAkZJXABQcj1%2BDtxo9Jw5bqbfgbMlguAgl9avgVPe0XXKMwLAWDwU%2FFdcFvTHg2QiUA%2F4U22QBtYG2%2BcjAwA9CwzT8mvAEHQ2Xk%2BBi4IA0pJJfhanKfcn0NogkHF6gvn1n%2FLHYRBEM3AnUC7uq9Yb9b3o4%2BmoAK5W3gnD24AdQb8nSzytVD5Gv2SNdVzvB38acTL8%2Bl8uByHYrmcwKDKYDhXfJBEBDFCeiulrsikPDgbhTdyl1bvFLY8OyH82zfwySkrvXslYPgcinQSfzlR4uQ2gTfk5mMUzrDHql4E9Y0Rjs4eQD5X7i6gx0PtldIe4G3WXBm7HYSpzg0QQ5JVgtVrd4OU2mXsXeEjLTTBYrGWeKDPEbSgepacC06EfBge2GnueRkwrBgUOe%2FL7wX%2B9DySbePbPQ9%2F%2Fgn8M8ALlfuPyrQNO0nYPeoOEZEa5FOy6iI75dbhHqjTQ74BaBJAytgxsm7Gpgn5z0D8TNH9Q3AL94kBfDUYfshI%2FpW5gNuxeiQxAO%2BF1PkEHon4jDJYa%2FblgWyDbHWHLBI7Lq90GZ%2FT%2BgotMjU07TlS1%2BjFC3Nr%2FDGgKx01IkdOx%2ByIrJNLXYVLccuKkc2PzsluZgJKPE6bQHVJgBN%2F4mOLxfVVMkzZ%2BgeOAdjR%2BCnwBAvlPCoeYivOhNV960xf6e7u4y6yiZxPDeUb4hrgn5AvAwvAxUUikKfZqoLVnE8PZ98RdWMw6%2BfLqQKNFQK0UAMGPa4AGwL%2BpfSa73j4pN%2FMdjOIj4h7RdcAaGKWAeuDmMMU4wk6PBJ4EOKm8PM8XN%2BukauWrEjHG3O3cEzMj1N8Da8TlOi0IepP0jcO84Carc5OASqPmjf2A%2F%2BuBtu1g%2FVCvTBykU3b0uPQmUXHE1ILpRquWfwD%2BEpead%2BobgPmM50wVqhR8ZY2L6bcRmGvfDOiLPweYV90K%2Bes53cQw4gPkUcn%2BVXIk6H%2FgbXEHySeS7QsfW39DN4f1Q0olYMw9ci1wPTBa%2Bpb47n4RWBT%2B1gl8mAX9W75%2B2LmQbuikuHXLE4zLoH%2BO5tyYX4tLl3t48PjJmfo0mdOguPmiUpQ94v77pKIy2cOlUjaabyoFkG8qBZBvKgWQbyr6APYBAAD%2F%2F%2FV0144AAAAGSURBVAMANfcoYab0%2BcwAAAAASUVORK5CYII%3D) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white) ![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)<br>
**Apps & Backend:** ![React Native](https://img.shields.io/badge/-React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Also used:** Kubernetes, Java, Angular, Power BI, QGIS.

**Languages spoken:** French (native) · English (C1) · Spanish (B2)

---

<div align="center">
  <i>Piano player (10+ yrs) · Alpinism & marathon running · Research-driven engineering</i>
</div>
