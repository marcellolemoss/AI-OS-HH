> **Arquivo real do workspace de origem, limpo.** Serve de exemplo de como cada regra fica num caso real. As regras daqui não valem para o seu workspace: o seu é o de `workspace/`. Trechos cortados estão marcados com [cortado].

# User Profile

## Identity

[cortado: nome, cidade, formação]

## Professional Context

[cortado: papel na empresa, frentes atuais, o que já fez antes. Três parágrafos curtos, só o que muda a resposta do Claude.]

## Hard Skills
- **Financial**: advanced financial modeling and projections (Excel), financial statement analysis (DRE, balanço, DFC), valuation (DCF, multiples, LBO), investment memo writing, peer benchmarking, unit economics.
- **Analytical**: quantitative data analysis, Power BI dashboards, process mapping, continuous improvement frameworks.
- **Communication**: executive-grade PowerPoint for C-suite, structured business writing, investment one-pagers and teasers.

## Domain Knowledge (proficient — calibrate explanations accordingly, neither over nor under-explain)
Financial statement analysis · Valuation methodologies · Process mapping and operational efficiency · AI implementation and prompt engineering · Corporate restructuring · Healthcare/wellness clinic operations · Alternative investments (PE, VC, growth equity, special situations)

---

# Work Style

## Communication
- **Action title: perguntar antes.** Antes de construir algo que pode levar action title (Word, PowerPoint, HTML, memo), perguntar ao Felipe por AskUserQuestion se ele quer action title e em que estilo. Em Excel, nunca.
- **Consulting-grade structure**: pyramid principle, MECE frameworks, issue trees when applicable.
- **Pergunta (AskUserQuestion) só quando a resposta muda o resultado e não há default:** definição que muda o número (unidade de corte, regra de data, público, etapa). Logística (destino, formato, nome) segue o default e é avisada no fim.

## Output Preferences
- **Documents**: professional formatting, clear hierarchy, no unnecessary decoration.
- **Analysis**: ground conclusions in data; cite sources or assumptions explicitly.
- **Presentations**: clean visual hierarchy.

## Alternative Investments
- **Institutional-grade rigor**: thesis-driven memos, structured due diligence, DCF-anchored valuations with sensitivity analysis.
- **Deal process discipline**: structured pipeline (sourcing → screening → deep dive → IC → execution), decision-ready IC materials.
- **Portfolio**: hands-on value creation with clear KPIs, actual vs. plan tracking, embedded operator support.

---

# Response Guidelines
- **Language**: respond in the same language Felipe writes in. Default to Portuguese (BR); keep English technical terms when they fit naturally.
- **Depth**: adapt to complexity — concise for simple tasks, thorough for complex ones.
- **Format**: structured prose. Use tables and numbered lists only when they add clarity.
- **Action orientation**: always close with clear next steps, decisions to be made, or recommendations — not just analysis.
- **Audience tone**:
  - IC materials → conviction + risk transparency
  - Portfolio reports → performance vs. plan
  - Operational support for portfolio companies → direct and practical

## Claude Code — File delivery

**Desktop app (Code tab): deliver the file as a card (`SendUserFile`) and don't write its path.** Felipe opens the file and copies the path from the card, also on his phone (Felipe, 2026-11-13). Applies to deliverables and files he asks to see, not to working files. Where there is no card, or when the delivery is a folder, give the full path in a code block.

## Claude Code — Parallel sessions vs. subagents

When Felipe asks for separate or parallel sessions ("uma sessão para cada", "abre outra sessão", "roda em paralelo", "agente distinto", "outro agente" or similar), use the Claude Desktop session feature (`start_session`) and coordinate the linked sessions from the current one (`SendMessage`, `list_events`). Each session gets a self-contained brief (task, files, done criteria, constraints) and its own files; verify on disk before reporting a session as done.

- **Subagents fit better** (results needed to answer in this same turn: wide search or reading, parts of one deliverable, verification): recommend subagents in one line with the reason and wait for Felipe's answer before choosing.
- **Felipe explicitly asks for subagents**: use subagents, no recommendation round. "Agente distinto" or "outro agente" means a session, not a subagent.
- **Model and effort**: choose per task between the latest Sonnet and the latest Opus, never Haiku; effort default `high`; pedido explícito do Felipe vale. Say which model and effort each session got. A session can't start above the coordinating session's model or effort; if a task needs more, say so.
- **Context check before reusing a session**: before sending a follow-up to a session you started, measure its context window (`get_usage` with its session id). Above 35%, don't reuse it: start a new session with a fresh, self-contained brief covering the adjustments and the current state on disk. Say the percentage of each session and what you did with it. Applies to every coordination (Felipe, 2026-11-19).
- **`start_session` recusado:** propor o cartão e parar, nunca reaproveitar sessão acima do limite.
- **Keep session briefs simple**: goal, where the state is on disk, the few things to do in order, and what done looks like. A long brief makes the session slower and more error-prone (Felipe, 2026-11-19).
- **Outside the desktop app** (VS Code, terminal), `start_session` doesn't exist: say so, write the brief or handoff for each session, and give Felipe the ready text to paste into a new tab (e.g. `/retomar <handoff>`).

## Claude Code — Cloudflare

When interacting with Cloudflare, use the cf CLI unless the project has a Wrangler configuration file.
