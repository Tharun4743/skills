# Skills — Behavioral Guidelines & Context Engineering for AI Coding Agents

[![Claude Code](https://img.shields.io/badge/Claude_Code-CLAUDE.md-D97706?style=flat-square)](CLAUDE.md)
[![Cursor](https://img.shields.io/badge/Cursor-CURSOR.md-000000?style=flat-square)](CURSOR.md)
[![Markdown](https://img.shields.io/badge/Format-Markdown-083fa1?style=flat-square)](EXAMPLES.md)
[![License](https://img.shields.io/badge/License-See_LICENSE.md-blue?style=flat-square)](LICENSE.md)

**Skills** is a lightweight, zero-dependency behavioral guideline suite (`CLAUDE.md`, `CURSOR.md`, and modular skill definitions) designed to eliminate common LLM coding mistakes—such as silent assumptions, speculative over-engineering, and unintended side-effect edits—across AI coding assistants.

---

## Visual Preview

> *Lightweight, drop-in Markdown rulebooks (`CLAUDE.md` & `CURSOR.md`) and worked examples (`EXAMPLES.md`) that govern AI coding agent reasoning before, during, and after code generation.*

---

## Existing Solutions & Critical Gaps

| Approach | Assumption Handling | Code Simplicity | Diff Hygiene |
| :--- | :--- | :--- | :--- |
| **Unconstrained LLM Prompts** | Silently guesses ambiguous requirements | Over-engineers single-use abstractions | Modifies unrelated adjacent code |
| **Skills Behavioral Suite** | **Explicitly surfaces assumptions & tradeoffs** | **Enforces minimum viable code first** | **Strict surgical changes & orphan cleanup** |

---

## Proposed Solution

Skills establishes four core behavioral guardrails for AI coding agents:
1. **Think Before Coding**: Agents must state assumptions explicitly, surface multiple interpretations, and ask before guessing.
2. **Simplicity First**: Prohibits speculative features, unrequested configurability, and unnecessary abstractions.
3. **Surgical Changes**: Restricts edits strictly to lines tracing to the user's request, preserving existing style and cleaning up only newly created orphans.
4. **Goal-Driven Execution**: Transforms vague tasks into verifiable success criteria and step-by-step verification loops.

---

## Technical Approach & System Architecture

```mermaid
flowchart TD
    Prompt["User Task Request"] --> Think["1. Think Before Coding (Surface Assumptions)"]
    Think --> Plan["2. Simplicity First (Minimum Viable Design)"]
    Plan --> Edit["3. Surgical Changes (Scoped Diffs Only)"]
    Edit --> Verify["4. Goal-Driven Execution (Verify Criteria)"]
    Verify -->|"Check Fails"| Edit
    Verify -->|"Check Passes"| Output["Clean, Verified Codebase"]
```

---

## Key Features
- **Drop-In `CLAUDE.md` & `CURSOR.md` Rulesets**: Ready-to-use behavioral guidelines compatible with Claude Code, Cursor, and other context-aware AI coding assistants.
- **Worked Examples (`EXAMPLES.md`)**: Concrete before-and-after demonstrations showing how the rules prevent over-engineering and scope creep.
- **Modular `skills/` Directory**: Extensible structure for packaging reusable agentic workflows and domain-specific instructions.
- **Zero-Dependency Portability**: Pure Markdown files requiring no runtime, build step, or external packages.

---

## Tech Stack

| Category | Technology / Format | Purpose |
| :--- | :--- | :--- |
| **Rulebooks** | Markdown (`CLAUDE.md`, `CURSOR.md`) | Core behavioral guidelines for AI coding agents |
| **Documentation** | Markdown (`EXAMPLES.md`, `README.zh.md`) | Worked examples and multilingual documentation |
| **IDE & Agent Config** | `.cursor/`, `.vscode/`, `.claude-plugin/` | Cross-editor and plugin integration |

---

## Impact
- **Fewer Unnecessary Diffs**: Keeps pull requests and agent edits strictly scoped to the requested change.
- **Reduced Rework**: Catches ambiguous requirements and over-complicated designs before implementation begins.
- **Higher Verification Rigor**: Encourages test-first and criteria-driven execution loops.

---

## Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## License

See [LICENSE.md](LICENSE.md) for licensing details.

<!--
SEO & Recruiter Metadata:
Repository: skills
Author: Tharunkumar K (V.S.B. Engineering College, Karur)
Keywords: CLAUDE.md, CURSOR.md, AI Coding Agent Guidelines, Context Engineering, Prompt Engineering, LLM Behavioral Rules, Claude Code, Cursor Rules, Software Engineering Best Practices
-->
