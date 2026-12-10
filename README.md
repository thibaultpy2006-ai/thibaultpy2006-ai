# Thibault Py

**Defensive security · detection & incident response · external attack surface**

BTS CIEL apprentice at Angers Loire Métropole (France) and founder of [Aurveil](https://aurveil-cyber.fr), an external attack surface audit service for small and medium businesses.
I build small, tested security tools and document what they *don't* do as carefully as what they do.

🇫🇷 French (native) · 🇬🇧 English (C2) · 🇪🇸 Spanish (C2)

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

## Currently

- **Aurveil** — modular EASM scanner in Python (FastAPI) producing prioritised audit reports. Always run under a written mandate; the code stays private because it serves client engagements.
- **Studies** — BTS CIEL (2026–2028), preparing **BTL1** and **AZ-900**, practising on TryHackMe, Hack The Box and PortSwigger Web Security Academy.

## Toolbox

- **Code** Python · FastAPI · SQLAlchemy · Git · Docker
- **Systems & network** Linux · nftables · Wireshark · Nmap
- **Security** Burp Suite · MITRE ATT&CK

## How I work

- I use AI assistants to write code. I review it, test it, and only publish what passes.
- Every public project states its **limits** in its README.
- Anything offensive happens in an isolated lab or under written authorisation — nothing else.

## Contact

📧 thibault.py@aurveil-cyber.fr · 🌐 [aurveil-cyber.fr](https://aurveil-cyber.fr)

<details>
<summary>🇫🇷 En français</summary>

Étudiant en BTS CIEL en alternance à Angers Loire Métropole et fondateur d'Aurveil, un service d'audit de surface d'attaque externe pour les PME.
Je construis de petits outils de sécurité testés, et j'écris leurs limites aussi clairement que leurs fonctions.
Projets publics : **cerberus** (leurre SSH, scoring ATT&CK, blocage nftables) et **mailauth-check** (contrôle passif SPF/DKIM/DMARC).
Contact : thibault.py@aurveil-cyber.fr

</details>
