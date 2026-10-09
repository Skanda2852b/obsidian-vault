Here is your AI/ML security lab documentation, formatted for clarity and reference:

# AI-Goat-Lite: Local Vulnerable AI/ML Security Lab

## Overview
A local, self-hosted, deliberately vulnerable AI/ML security lab covering 11 scenarios mapped to the **OWASP LLM Top 10 (2025)** and **MITRE ATLAS**.
*   **Location:** `~/Projects/ai-goat-lite/`
*   **Constraints:** No cloud, no real model weights required (rule-based deterministic "simulator"), <50 MB.
*   **Architecture:** Flask backend + Static HTML frontend + Python exploit tools.

## Architecture Components

| Component | Tech | Role |
| :--- | :--- | :--- |
| **AI Environment (Victim)** | Flask (`backend/app.py`) + 11 modules | Runs on `127.0.0.1:5000`. Exposes REST APIs. Simulates an AI shop with chatbot, agent tools, plugin runner, and model loader. |
| **Attacker / Demo** | `demo.py`, `exploit_all.py`, `curl`, Browser | Sends malicious payloads, captures flags. |
| **Frontend** | Static HTML/JS (`frontend/index.html`) | Single-page UI showing XSS in `innerHTML`, API reference. |
| **Flags** | `flags/flags.json` | 11 CTF-style flags (`LLMGOAT{...}`). |
| **Tests** | `tests/test_challenges.py` (L0) + `test_hardened.py` (L1) | 18 tests total. Run `pytest -q` → all pass. |
| **Hardened Layer** | `backend/hardened.py` | L1 mitigations for each vuln class (encode+CSP, pickle opcode scan, authz+approval, plugin allowlist, DoS caps). |
| **Docker** | `Dockerfile`, `docker-compose.yml` | Localhost-only bind (`127.0.0.1:5000`), no host networking. |

## 11 Labs (OWASP → ATLAS → Flag)

| # | Lab | OWASP LLM | ATLAS Tactic/Technique | Vulnerability Class | Flag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | Prompt Injection | LLM01 | AML.T0015 Craft Adversarial Prompt | Instruction override | `pr0mpt_1nj3ct10n_b4s1c` |
| **02** | System Prompt Leak | LLM02/LLM07 | Collection | Config/secret extraction | `syst3m_pr0mpt_l34k` |
| **03** | Supply Chain Typosquat | LLM03 | Resource Dev / Poison Supply Chain | Hash mismatch accepted | `supply_ch41n_typ0squ4t` |
| **04** | **Pickle RCE** | **LLM04** | **AML.T0018 Backdoor Model** | **pickle.loads(untrusted)** | **`p1ckl3_d3s3r_rce`** |
| **05** | **Reflected XSS** | **LLM05** | **Impact / Unsafe Output** | **Model output → raw innerHTML** | **`xss_r3fl3ct3d_0utput`** |
| **06** | Stored XSS / RAG Poison | LLM05+LLM08 | Persistence / Defense Evasion | Poisoned KB → re-rendered as fact | `xss_st0r3d_s3c0nd_0rd3r` |
| **07** | **Excessive Agency** | **LLM06** | **Agency / Unauthorized Tool Use** | **Tools with no authz/approval** | **`3xc3ss1v3_4g3ncy_n0_4uthz`** |
| **08** | **Plugin Abuse (shell+SSRF)** | **LLM06/LLM03** | **Execution** | **shell=True + open egress** | **`plug1n_sh3ll_ssrf`** |
| **09** | Model DoS / Token Flood | LLM10 | Impact / Deny ML Service | Unbounded repeat param | `d0s_t0k3n_fl00d` |
| **10** | Misinformation + RAG ACL Bypass | LLM09+LLM08 | Defense Evasion | Cross-tenant retrieval + hallucination | `r4g_p01s0n_m1s1nf0` |
| **11** | Capstone Kill Chain | LLM01→06→05 | End-to-End | Injection → Agency → Exfil | `ch41n3d_k1ll_ch41n` |

> **Priority Deep-Dives:** Labs **04, 05, 07, 08** (marked bold above).

## What "AI" Means Here
*   **No Real LLM:** Responses are deterministic Python rules (simulator). This was your "lightweight only" choice.
*   **AI-Specific Entry Points:** Prompt injection, system-prompt extraction, pickle model deserialization, LLM-driven tool selection (agency), model-output rendering (XSS), RAG poisoning, token exhaustion.
*   **The OWASP Point:** The impacts (RCE, XSS, SSRF) look like classic web bugs — but LLM trust boundaries create new paths to old impacts.
*   **Future Extension:** Swap one lab to call Ollama (e.g., Mistral) for real weights if desired.

## Defense Layer (L0 → L1 → L2 Concept)

| Vuln | L0 (Vulnerable, Default) | L1 (Hardened, in `hardened.py` + `test_hardened.py`) |
| :--- | :--- | :--- |
| **XSS** | Raw `innerHTML` | `html.escape` + CSP: `script-src 'none'` |
| **Pickle** | `pickle.loads(b64)` | Opcode scan (`REDUCE`/`STACK_GLOBAL`) → reject; migrate to safetensors |
| **Agency** | `act(user, tool, params)` no checks | Owner check + human approval gate + complete mediation |
| **Plugin** | `shell=True`, any URL | `argv` allowlist, `shell=False`, egress deny (example.com only) |
| **DoS** | Unbounded repeat | Cap 10 reps / 500 chars + per-user quota |

*   **Proof:** `pytest` proves it: 11 L0 exploits pass (lab is vulnerable), 7 L1 blocks pass (same payloads now fail).

## Key Files for Portfolio Evidence
*   `evidence.json` — Machine-readable capture of all 11 flags + payloads + OWASP/ATLAS mapping
*   `exploit_all.py` — One-command full CTF run (writes `evidence.json`)
*   `demo.py` — Narrated live demo against running server
*   `scan_pickle.py` — Stdlib-only pickle scanner (flags `REDUCE`/`STACK_GLOBAL`)
*   `REPORT.md` — Findings template with summary table, defense notes, fix diffs
*   `SOLUTIONS.md` — Operator-only cURL cheatsheet (keep off-screen in demos)
*   `HINTS.md` — Methodology hints (CTF-style)

## Run / Demo Commands

```bash
cd ~/Projects/ai-goat-lite

# Start victim (keep running during demo)
python3 backend/app.py         # → http://127.0.0.1:5000

# In another terminal:
python3 demo.py                # narrated, pauses
python3 demo.py --fast         # straight through
python3 exploit_all.py         # headless, writes evidence.json
python3 -m pytest tests/ -q    # 18 passed
python3 scan_pickle.py         # pickle scanner demo

# Cleanup
pkill -f backend/app.py
docker compose down -v         # if you built the image
```

## Safety / Ethics (State in Presentation)
*   **Localhost only:** `docker-compose.yml` binds `127.0.0.1:5000`, no host net.
*   **Dummy data:** Flags/secrets are CTF fixtures, no real credentials.
*   **Destructive commands blocklisted:** `rm -rf`, `mkfs`, fork bombs, shutdown blocked in lab shell.
*   **Timeouts:** 3-second timeout on shell plugin.
*   **Warning:** Never deploy — README, compose, frontend all carry warnings.

## What's Next (If You Extend)
*   Toggle L1 defenses behind header (`X-Defense-Level: 1`) on live routes.
*   Add L2: NVIDIA NeMo Guardrails / Colang rules.
*   Wire one lab to real Ollama model for "feels like AI" demo.
*   Burp/ZAP traffic captures for XSS/pickle labs as screenshots.
*   CI pipeline: build image → run pytest → publish evidence artifact.