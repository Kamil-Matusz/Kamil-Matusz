## Hi there 👋

I'm Kamil,
Junior Back-end Developer

## 🛠️ Tech Stack

<div align="center">
<table>
  <tr>
    <td align="right" width="140"><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=java,cs,py,js,ts&theme=dark" alt="Java, C#, Python, JavaScript, TypeScript" /></td>
  </tr>
  <tr>
    <td align="right"><b>Back-end</b></td>
    <td><img src="https://skillicons.dev/icons?i=spring,dotnet&theme=dark" alt="Spring, .NET" /></td>
  </tr>
  <tr>
    <td align="right"><b>Front-end</b></td>
    <td><img src="https://skillicons.dev/icons?i=vue,react&theme=dark" alt="Vue.js, React" /></td>
  </tr>
  <tr>
    <td align="right"><b>Databases</b></td>
    <td><img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb&theme=dark" alt="MySQL, PostgreSQL, MongoDB" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/microsoftsqlserver/microsoftsqlserver-original.svg" height="48" alt="Microsoft SQL Server" /></td>
  </tr>
  <tr>
    <td align="right"><b>DevOps &amp; Cloud</b></td>
    <td><img src="https://skillicons.dev/icons?i=docker,kubernetes,azure&theme=dark" alt="Docker, Kubernetes, Azure" /></td>
  </tr>
</table>
</div>

## 📜 Certifications

<table>
  <tr>
    <td width="120" align="center" valign="middle">
      <a href="https://learn.microsoft.com/en-us/users/kamilmatusz-6173/credentials/84ab5830d1b8a97e"><img src="https://learn.microsoft.com/en-us/media/learn/certification/badges/microsoft-certified-fundamentals-badge.svg" width="100" alt="Microsoft Certified: Azure Fundamentals badge" /></a>
    </td>
    <td valign="middle">
      <b>Microsoft Certified: Azure Fundamentals</b> (AZ-900)<br>
      <sub>Issued by Microsoft · November 2023</sub>
      <p>Cloud concepts · Azure architecture and services · Azure management and governance</p>
      <a href="https://learn.microsoft.com/en-us/users/kamilmatusz-6173/credentials/84ab5830d1b8a97e"><img src="https://img.shields.io/badge/Verify%20credential-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Verify credential" /></a>
    </td>
  </tr>
</table>

## 🤖 AI & Automation

Coding conventions, security checks and workflow helpers that I package as agent skills, so AI coding agents follow the same rules in every project.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 Agent Skills</h3>
      <a href="https://github.com/Kamil-Matusz/skills"><code>Kamil-Matusz/skills</code></a>
      <p>
        <img src="https://img.shields.io/github/directory-file-count/Kamil-Matusz/skills/skills?type=dir&label=skills&color=D97757" alt="Skills count" />
        <img src="https://img.shields.io/badge/agents-Claude%20Code%20·%20Cursor%20·%20Codex-14171D" alt="Claude Code, Cursor, Codex" />
      </p>
      <p>Portable <code>SKILL.md</code> skills for any agent that reads the format. Install one, several or all of them once and reuse them in every project.</p>
      <pre>npx skills add Kamil-Matusz/skills --list</pre>
      <a href="https://github.com/Kamil-Matusz/skills"><img src="https://img.shields.io/badge/Source%20code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code" /></a>
    </td>
    <td width="50%" valign="top">
      <h3>🔌 Claude Code Plugins</h3>
      <a href="https://github.com/Kamil-Matusz/claude-skills"><code>Kamil-Matusz/claude-skills</code></a>
      <p>
        <img src="https://img.shields.io/github/directory-file-count/Kamil-Matusz/claude-skills/plugins?type=dir&label=plugins&color=D97757" alt="Plugins count" />
        <img src="https://img.shields.io/badge/Claude%20Code-marketplace-14171D?logo=claude&logoColor=D97757" alt="Claude Code marketplace" />
      </p>
      <p>Personal plugin marketplace: skills grouped into plugins by technology (<code>spring</code>, <code>react</code>, <code>security</code>), installed and versioned with <code>/plugin</code>.</p>
      <pre>/plugin marketplace add Kamil-Matusz/claude-skills</pre>
      <a href="https://github.com/Kamil-Matusz/claude-skills"><img src="https://img.shields.io/badge/Source%20code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code" /></a>
    </td>
  </tr>
</table>

**Highlights**

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🛡️ dependency-check</h3>
      <p>Before a PyPI or npm package is added, checks that it exists, how old it is, its release history and install scripts. Stops slopsquatting: installing a package the AI made up.</p>
    </td>
    <td width="33%" valign="top">
      <h3>🔍 skill-audit</h3>
      <p>Audits a third-party skill, plugin or MCP server before it is installed: hidden instructions, network calls, secret reads, obfuscation, persistence.</p>
    </td>
    <td width="33%" valign="top">
      <h3>🗺️ gateway-mapping-check</h3>
      <p>Verifies that every Spring controller endpoint has a matching <code>apiGateway</code> mapping in the Helm <code>values.yaml</code>, so no route ships unreachable.</p>
    </td>
  </tr>
</table>

<details>
<summary><b>All skills</b></summary>
<br>

| Skill | What it does | Install via |
| --- | --- | --- |
| `given-when-then-tests` | Structures Java tests with `//given` / `//when` / `//then` sections | npx · `spring` plugin |
| `prefer-final-variables` | Marks Java variables `final` where it is safe for Hibernate, Jackson and Spring proxies | npx · `spring` plugin |
| `gateway-mapping-check` | Spring controller endpoints vs Helm `apiGateway` mappings | npx |
| `dependency-check` | Slopsquatting and typosquatting guard for PyPI and npm | npx |
| `skill-audit` | Security audit of third-party skills, plugins and MCP servers | npx · `security` plugin |
| `context-budget` | Token cost of `AGENTS.md`, `CLAUDE.md` and skill descriptions at startup | npx |
| `no-em-dash` | Plain hyphens instead of em and en dashes in written output | npx |
| `git-commit-push` | Stage, commit and push, only when invoked as `/git-commit-push` | npx |
| `brain-wiki` | Obsidian vault maintained as an LLM Wiki | npx |
| `vercel-react-best-practices` | 70 React and Next.js performance rules, curated from Vercel Engineering (MIT) | `react` plugin |

</details>

**Agents I work with daily**

<img src="img/ai-agents.svg" height="48" alt="Claude Code, Codex, Cursor, GitHub Copilot" />

## 🚀 Selected Work

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/Kamil-Matusz/PetroTrend"><img src="img/petrotrend.svg" alt="PetroTrend project banner" width="100%" /></a>
      <br><sub>Spring Boot · React · MongoDB · Azure</sub><br><br>
      <a href="https://mango-desert-058d15b03.5.azurestaticapps.net/notowania"><img src="https://img.shields.io/badge/Live%20demo-2EA043?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live demo" /></a>
      <a href="https://github.com/Kamil-Matusz/PetroTrend"><img src="https://img.shields.io/badge/Source%20code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code" /></a>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/Kamil-Matusz/CertiBlock"><img src="img/certiblock.svg" alt="CertiBlock project banner" width="100%" /></a>
      <br><sub>.NET · React · Ethereum · Polygon</sub><br><br>
      <a href="https://github.com/Kamil-Matusz/CertiBlock"><img src="https://img.shields.io/badge/Source%20code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/Kamil-Matusz/JobDeck"><img src="img/jobdeck.svg" alt="JobDeck project banner" width="100%" /></a>
      <br><sub>FastAPI · React · PostgreSQL · Google Drive</sub><br><br>
      <a href="https://github.com/Kamil-Matusz/JobDeck"><img src="https://img.shields.io/badge/Source%20code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code" /></a>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/Kamil-Matusz/CleanArchitecture"><img src="img/clean-architecture.svg" alt="Clean Architecture project banner" width="100%" /></a>
      <br><sub>ASP.NET Core · DDD · CQRS</sub><br><br>
      <a href="https://github.com/Kamil-Matusz/CleanArchitecture"><img src="https://img.shields.io/badge/Source%20code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code" /></a>
    </td>
  </tr>
</table>

<details>
<summary><b>All projects</b></summary>
<br>

### Full-stack apps

| Project | Year | What it is | Stack | Links |
| --- | --- | --- | --- | --- |
| **JobDeck** | 2026 | Private job application tracker: recruitment stages on a Kanban, CVs on your own Google Drive | Python, FastAPI, PostgreSQL, React, TypeScript | [Code](https://github.com/Kamil-Matusz/JobDeck) |
| **PetroTrend** | 2026 | Fuel price tracker (ON, PB95, PB98, LPG) with a dashboard styled after a station price pylon | Spring Boot, MongoDB, React, TypeScript, Azure | [Code](https://github.com/Kamil-Matusz/PetroTrend) · [Live](https://mango-desert-058d15b03.5.azurestaticapps.net/notowania) |
| **Stock Alert Bot** | 2026 | Low/high price targets for any stock, Telegram alert when one is hit | React, TypeScript, Supabase, GitHub Actions | [Code](https://github.com/Kamil-Matusz/stock-alert-bot) · [Live](https://kamil-matusz.github.io/stock-alert-bot/) |
| **Asklepios** | 2024 | System supporting medical facilities, engineering thesis | .NET, Vue.js | [Code](https://github.com/Kamil-Matusz/Asklepios) |
| **Shot Blasting Machines** ⭐ 1 | 2024 | Production and sales support for a shot-blasting machine manufacturer | Spring Boot, Vue.js | [Code](https://github.com/Kamil-Matusz/Shot-Blasting-Machines) |
| **Library Management System** ⭐ 1 | 2023 | Library management with book borrowing | C#, .NET | [Code](https://github.com/Kamil-Matusz/LibraryManagmentSystem) |

### Research and data

| Project | Year | What it is | Stack | Links |
| --- | --- | --- | --- | --- |
| **CertiBlock** | 2025 | Efficiency of Ethereum and Polygon for issuing and verifying digital certificates | .NET, React, MongoDB, Blockchain | [Code](https://github.com/Kamil-Matusz/CertiBlock) |
| **StockMarket** ⭐ 1 | 2024 | Stock exchange entities and dependencies modelled as a graph | Python, Neo4j | [Code](https://github.com/Kamil-Matusz/StockMarket) |

### Templates and learning

| Project | Year | What it is | Stack | Links |
| --- | --- | --- | --- | --- |
| **Clean Architecture** | 2026 | <code>dotnet new</code> template for ASP.NET Core Web API, Onion Architecture | C#, ASP.NET Core | [Code](https://github.com/Kamil-Matusz/CleanArchitecture) |
| **Algorithms & Data Structures** | 2025 | Classic data structures and algorithms | Java | [Code](https://github.com/Kamil-Matusz/Algoritms-DataStructures) |
| **Design Patterns** | 2025 | Common design patterns, each with a small example | Java | [Code](https://github.com/Kamil-Matusz/Design-Patterns) |

### Mobile and desktop

| Project | Year | What it is | Stack | Links |
| --- | --- | --- | --- | --- |
| **MobileExchange** | 2023 | Currency exchange app: live rates, converter, nearby exchange offices on a map | Kotlin, Android | [Code](https://github.com/Kamil-Matusz/MobileExchange) |
| **HairDresser** ⭐ 1 | 2022 | Desktop app for managing a hair salon | Java, JavaFX | [Code](https://github.com/Kamil-Matusz/HairDresser-JavaFX) |

</details>

## 🌐 Socials

<div align="center">
  <a href="https://kamil-matusz.github.io/Portfolio/"><img src="img/social-portfolio.svg" height="60" alt="Portfolio: kamil-matusz.github.io" /></a>&nbsp;<a href="https://www.linkedin.com/in/kamil-matusz/"><img src="img/social-linkedin.svg" height="60" alt="LinkedIn: kamil-matusz" /></a>&nbsp;<a href="mailto:matuszkamil076@gmail.com"><img src="img/social-email.svg" height="60" alt="Email: matuszkamil076@gmail.com" /></a>
</div>

## 📊 My profile stats

<div align="center">
  <a href="https://github.com/Kamil-Matusz">
    <img src="https://streak-stats.demolab.com?user=Kamil-Matusz&theme=rising-sun&hide_border=true&exclude_days=Sun" alt="GitHub streak" />
  </a>
</div>

<div align="center">
  <a href="https://github.com/Kamil-Matusz">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Kamil-Matusz&theme=slateorange" alt="GitHub stats" />
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Kamil-Matusz&theme=slateorange" alt="Most commit language" />
  </a>
</div>
