<div align="center">

# 🛡️ AegisRail

**Privacy-preserving AML corridor attestation & ISO 20022 compliance simulator**

*Zero build step · Zero dependencies · Single-file offline prototype*

[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-38604A?style=flat-square)](index.html)
[![Standard](https://img.shields.io/badge/ISO%2020022-pain.001.001.09-2F6390?style=flat-square)](#core-engines)
[![Architecture](https://img.shields.io/badge/corridor-5--hop%20attestation-B9975B?style=flat-square)](#corridor-architecture)
[![Deploy](https://img.shields.io/badge/Vercel-ready-24363D?style=flat-square&logo=vercel)](#run--deploy)

[Corridor Architecture](#corridor-architecture) · [Scenarios](#scenarios) · [Core Engines](#core-engines) · [Run & Deploy](#run--deploy)

</div>

---

## Why AegisRail?

Cross-border payments pass through multiple correspondent banks, forcing each hop to either **blindly trust upstream screening** or **re-screen exposed PII** from scratch.  

**AegisRail** simulates a 5-hop correspondent corridor where every bank verifies and re-signs a hash-chained `pain.001.001.09` payload—catching mid-flight tampering, enforcing ISO 20022 rules, and masking customer PII in correspondent views without breaking compliance checks.

---

## Corridor Architecture

Each hop verifies the incoming payload hash and appends its own cryptographic attestation before forwarding to the next institution:

```mermaid
flowchart LR
    N1["<b>Hop 1 · Mumbai</b><br/>Originating Bank<br/><code>AEGIMUMBXXX</code>"]
    N2["<b>Hop 2 · Dubai</b><br/>Correspondent 1<br/><code>AEGIDXBXXX</code>"]
    N3["<b>Hop 3 · London</b><br/>Correspondent 2<br/><code>AEGIGB2LXXX</code>"]
    N4["<b>Hop 4 · Frankfurt</b><br/>Correspondent 3<br/><code>AEGIDEFFXXX</code>"]
    N5["<b>Hop 5 · New York</b><br/>Beneficiary Bank<br/><code>AEGIUS33XXX</code>"]

    N1 -->|"sig₁ + pain.001"| N2
    N2 -->|"sig₂"| N3
    N3 -->|"sig₃"| N4
    N4 -->|"sig₄ ✓"| N5
    N4 -.->|"Tamper detected<br/>SIGNATURE_MISMATCH_BLOCKED"| X["⛔ Halted"]

    style N1 fill:#E1EEF7,stroke:#2F6390,color:#24363D
    style N2 fill:#E0EBDD,stroke:#38604A,color:#24363D
    style N3 fill:#E0EBDD,stroke:#38604A,color:#24363D
    style N4 fill:#E0EBDD,stroke:#38604A,color:#24363D
    style N5 fill:#E0EBDD,stroke:#38604A,color:#24363D
    style X fill:#F8E2D8,stroke:#B0533A,color:#7C2D1E
```

---

## Scenarios

| # | Scenario | Payload & Corridor Behavior | Expected Outcome |
| :-: | :--- | :--- | :--- |
| **1** | **Clean payment** | `$12,500 USD` · Arjun Mehta → Sarah Mitchell (`SUPP`) | All 5 hops attested (`✓ ATTESTED`) |
| **2** | **Tamper attack** | Mid-flight payload mutation before Hop 4 (Frankfurt) | Halted with `SIGNATURE_MISMATCH_BLOCKED` |
| **3** | **Sanctioned lookalike** | `€9,800 EUR` · `Viktar Petrau` → `Maria Santos` (`SERV`) | Flagged by Levenshtein watchlist screening |
| **4** | **Structuring pattern** | `$9,950 USD` (`LOAN`) just under `$10,000` LCTR threshold | Velocity & threshold calibration alert |

---

## Core Engines

<table>
<tr>
<td width="50%" valign="top">

### 🔒 Privacy-Preserving Dual View
Toggle between **Originating Bank** and **Correspondent Bank**:
- **Masked:** Debtor/Creditor names, IBANs, and remittance text
- **Preserved:** Amount, currency, purpose code, and hop signatures for routing & compliance

</td>
<td width="50%" valign="top">

### 📜 ISO 20022 Live Validator
Real-time checks against `pain.001.001.09`:
- ISO 13616 **mod-97** IBAN verification (`DbtrAcct` & `CdtrAcct`)
- Allowed purpose codes (`SUPP`, `SERV`, `LOAN`, `GDDS`, `HLRP`)
- Corridor cap (`1,000,000`) & dynamic LCTR threshold

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 Fuzzy Screening & Calibration
- **Levenshtein similarity** scoring against watchlist entries
- Live **match threshold** slider (`60%`–`97%`)
- Configurable **LCTR** (`$1k`–`$50k`) & **velocity cap** (`3`–`30 txns/hr`)

</td>
<td width="50%" valign="top">

### 📊 ROI Calculator & Audit Export
- Compares legacy false-positive analyst costs vs. AegisRail
- Live **SVG corridor network graph**
- One-click **JSON audit trail** copy & `.json` download

</td>
</tr>
</table>

---

## Run & Deploy

### Local
Open [`index.html`](index.html) directly in any browser—no server or install required—or serve locally:

```bash
npx serve .
# or: python -m http.server 8000
```

### Vercel
1. Import **`Gurucharan-V/aegis-rail`** on [vercel.com/new](https://vercel.com/new).
2. Set Framework Preset to **Other**, leave Build Command empty, and Output Directory as `./` (configured via [`vercel.json`](vercel.json)).
3. Deploy—pushes to `main` auto-deploy.

---

<details>
<summary><b>Prototype Implementation Notes</b></summary>

- **Self-contained:** Single [`index.html`](index.html) (~28 KB) with inline CSS, vanilla JS, and inline SVG—no CDN calls, works completely offline.
- **Signatures:** Uses a deterministic local FNV-style hash chain for inspectability in a browser prototype; a production deployment would use Ed25519 / WebCrypto `crypto.subtle.sign` per hop.
- **Data:** All names, IBANs, BICs, and transaction amounts are synthetic.

</details>
