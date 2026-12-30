# Thibault Py

**Defensive security · detection & incident response · external attack surface**

Cybersecurity apprentice (BTS CIEL) at Angers Loire Métropole, France, and founder of [Aurveil](https://aurveil-cyber.fr), an external attack surface audit service for small and medium businesses.
I build small, tested security tools and document what they *don't* do as carefully as what they do.

**Languages:** French (native) · English (fluent) · Spanish (fluent)

---

## Detection & response

| Project | What it does | Status |
|---|---|---|
| [**cerberus**](https://github.com/thibaultpy2006-ai/cerberus) | SSH decoy → explainable incident scoring mapped to MITRE ATT&CK → automatic blocking with nftables, behind safety guardrails | `v2` · 58 tests · demo on an isolated network |

```text
attacker ──▶ SSH decoy ──▶ event log ──▶ ATT&CK scoring ──▶ guardrails ──▶ nftables block
```

## Passive EASM toolkit

Three small CLIs that look at a company the way an attacker would from the outside — **without sending a single intrusive request** to its servers. They are the open-source side of what Aurveil does for clients.

| Project | Attack surface | Data source |
|---|---|---|
| [**mailauth-check**](https://github.com/thibaultpy2006-ai/mailauth-check) | Email spoofing: SPF, DKIM, DMARC | public DNS |
| [**subcertwatch**](https://github.com/thibaultpy2006-ai/subcertwatch) | Forgotten subdomains, with baseline diffing for monitoring | Certificate Transparency (crt.sh) |
| [**headercheck**](https://github.com/thibaultpy2006-ai/headercheck) | Missing HTTP security headers (HSTS, CSP, clickjacking…) | one GET request, like a browser |

```text
            ┌─ mailauth-check ─▶ can its domain be spoofed by email?
company ────┼─ subcertwatch   ─▶ which subdomains has it forgotten?
            └─ headercheck    ─▶ are its websites hardened?
```

All three offer `--json` output and are tested offline, with fake DNS, crt.sh or HTTP data.

## Side project

- [**cyberglobe**](https://github.com/thibaultpy2006-ai/cyberglobe) — live 3D globe of ransomware claims and actively exploited vulnerabilities (CISA KEV), built on public feeds only. FastAPI + WebSocket + CesiumJS.

## Currently

- **Aurveil** — modular EASM scanner in Python (FastAPI) producing prioritised audit reports for SMEs. Active testing only under a written mandate; pre-sales checks are limited to publicly available information. The code stays private because it serves client engagements.
- **Studies** — BTS CIEL, cybersecurity track (2026–2028), apprenticeship in a local government IT environment.
- **Home lab** — isolated VMware network (Kali + Windows target) to practise attack and detection without touching anything real.
- **Local AI pentest agent** (private repo) — a local LLM (Ollama, Qwen 2.5), never a hosted one, proposes the next recon/exploitation step from the current session state, under a hard-coded scope guard that confines it to lab-only IP ranges and refuses anything else outright. Still at the evaluation stage: a fixed set of simulated scenarios (including a prompt-injection trap) scores the model's suggestions automatically; it has not yet been run end-to-end against a live lab target (Juice Shop / Metasploitable). On a real mandate target, the model only proposes — a human reviews and executes.

## Write-ups

- [**WannaCry static analysis**](writeups/wannacry-static-analysis.md) — metadata spoofing, entropy, embedded-resource extraction, C2 config decoding and ransom-note recovery from a real, live WannaCry sample, never executed, in an isolated lab.

## Learning path

| Done / ongoing | Next |
|---|---|
| TryHackMe · Hack The Box · PortSwigger Web Security Academy | **BTL1** (Blue Team Level 1) |
| Python scripting, Linux, networking | **AZ-900** (Azure Fundamentals) |

## Toolbox

- **Code** — Python · FastAPI · SQLAlchemy · Git · Docker
- **Systems & network** — Linux · nftables · Wireshark · Nmap
- **Security** — Burp Suite · MITRE ATT&CK

## How I work

- **AI-assisted, human-checked.** I use AI assistants to write code; I review it, test it, and only publish what passes.
- **Limits first.** Every public project says what it does *not* cover.
- **Authorisation only.** Anything offensive happens in an isolated lab or under written permission — nothing else.

## Contact

Email: thibault.py@aurveil-cyber.fr · Website: [aurveil-cyber.fr](https://aurveil-cyber.fr)
