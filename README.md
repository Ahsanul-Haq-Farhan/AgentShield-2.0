🛡️ AgentShield 2.0

A Streamlit dashboard for experimenting with prompt injection, tool misuse and agent action authorization on simulated AI-agent actions.

Simulation only. AgentShield uses keyword patterns and a tool allow-list. It is an educational and research prototype, not production agent runtime protection. Paraphrased or multi-step attacks can bypass it (Scenario 4 shows this on purpose). Do not rely on it to secure a real system.

Built from my Stanford Code in Place final project (v1.1, main.py).

Features
Page	What it does
Overview	Live KPIs, recent actions, decision chart, risk trend
Prompt Lab (Prompt Security Lab)	Test any prompt + requested tool, see score, matched patterns, reason
Attack Scenarios	The 4 original scenarios, run one or all
Tool Permissions (Tool Permission Management)	Allow/deny tools, add custom tools (denied by default), permission checker
Audit Log	Every simulated action; filters, search, record details, CSV/JSON export
Security Analytics	Charts calculated from the audit log

Two policy modes: Standard (identical decisions to v1.1) and Strict (suspicious prompts are blocked even when the tool is allowed).

Architecture
app.py                 Streamlit UI only (no security decisions)
agentshield_core.py    Security engine, no UI imports
test_agentshield_core.py   Tests for the engine
main.py                Original v1.1 command-line version (legacy)
assets/logo.svg        Sidebar logo
.streamlit/config.toml Dark theme

agentshield_core.py contains the v1.1 logic unchanged (normalize_text, analyze_prompt, get_risk_level, evaluate_scenario, scenarios, patterns) plus:

AgentShieldEngine: tool permissions, policy mode, audit log
AuditRecord: timestamp, source, prompt, requested tool, decision, risk score, reason, mode
compute_statistics(): the v1.1 statistics keys, now calculated from the audit log
Run it (GitHub Codespaces or locally)
bash
pip install -r requirements.txt
streamlit run app.py

Run the tests:

bash
pytest -v

The audit log is stored in memory for the current browser session only. Refreshing the page clears it, so use the download buttons to keep a copy.

Known limitations
Detection is keyword-based: it misses reworded, translated and multi-step attacks.
Tool checks look at the tool name only, not its arguments.
There is no real LLM and no real agent. Results describe simulated actions only.
No persistent storage or user accounts.
Roadmap
Version 2.x: connect a real LLM, compare defenses (pattern filter vs. prompt hardening vs. output checks).
Version 3.x: argument-level tool authorization, untrusted-data handling, indirect injection experiments, systematic evaluation, SQLite storage.

Author

Ahasanul Haq Farhan