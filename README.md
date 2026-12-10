# Thibault Py

**Defensive security · detection & incident response · external attack surface**

Cybersecurity apprentice (BTS CIEL) at Angers Loire Métropole, France, and founder of [Aurveil](https://aurveil-cyber.fr), an external attack surface audit service for small and medium businesses.
I build small, tested security tools and document what they *don't* do as carefully as what they do.

**Languages:** French (native) · English (C2) · Spanish (C2)

---

## Featured projects

| Project | What it does | Status |
|---|---|---|
| [**cerberus**](https://github.com/thibaultpy2006-ai/cerberus) | SSH decoy → explainable incident scoring mapped to MITRE ATT&CK → automatic blocking with nftables, behind safety guardrails | `v2` · 58 tests · demo on an isolated network |
| [**mailauth-check**](https://github.com/thibaultpy2006-ai/mailauth-check) | Passive SPF / DKIM / DMARC check from public DNS only — no intrusive request to the target | `v0.1` · 27 tests · CLI + Python library |

```text
cerberus        attacker ──▶ SSH decoy ──▶ event log ──▶ ATT&CK scoring ──▶ guardrails ──▶ nftables block
mailauth-check  domain   ──▶ public DNS (SPF · DKIM · DMARC) ──▶ findings + remediation hints
```

**Why these two?** One covers the *inside* of a network (detect an intruder, explain the score, contain automatically). The other covers what a company exposes to the *outside* (is its email domain spoofable?). That is the same split as my work: blue team on one side, attack surface on the other.

## Currently

- **Aurveil** — modular EASM scanner in Python (FastAPI) producing prioritised audit reports for SMEs. Always run under a written mandate; the code stays private because it serves client engagements.
- **Studies** — BTS CIEL, cybersecurity track (2026–2028), apprenticeship in a local government IT environment.
- **Home lab** — isolated VMware network (Kali + Windows target) to practise attack and detection without touching anything real.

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
