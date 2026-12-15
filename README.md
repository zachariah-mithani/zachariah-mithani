<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0a0b,55:5a1f10,100:ff5a36&height=240&section=header&text=Zachariah%20Mithani&fontSize=60&fontColor=fff1ec&fontAlignY=36&desc=%2F%2F%20security-focused%20AI%20systems&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Zachariah Mithani" />

<a href="https://aplosec.si">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=FF5A36&center=true&vCenter=true&width=640&lines=Security-focused+AI+systems+builder;Founder+%40+AploSec;Making+AI-built+apps+ship+secure" alt="typing" />
</a>

<br/><br/>

<a href="https://aplosec.si"><img src="https://img.shields.io/badge/aplosec.si-FF5A36?style=for-the-badge" /></a>
<a href="https://aplosai.com"><img src="https://img.shields.io/badge/aplosai.com-1A1A1D?style=for-the-badge" /></a>

<br/>

<img src="https://img.shields.io/badge/CVEs-543-FF5A36?style=flat-square&labelColor=0a0a0b" />
<img src="https://img.shields.io/badge/Based-USA-FF5A36?style=flat-square&labelColor=0a0a0b" />
<img src="https://komarev.com/ghpvc/?username=zachariah-mithani&label=Views&color=ff5a36&style=flat-square&labelColor=0a0a0b" />

</div>

<br/>

## `// whoami`

```text
┌──(zach㉿aplos)-[~]
└─$ whoami --verbose

  name         Zachariah Mithani
  role         Founder, security-focused AI systems builder
  building     AploSec: proof-by-execution security for AI coding agents
  also         Aplos AI (automation for small businesses)
  based        USA
  focus        Command injection · SSRF · access control · MCP servers · agent tooling

└─$ _
```

<br/>

## `// 01. AploSec`

AploSec boots an app, attacks it with real requests, and reports only what it proved. It runs as a hook inside the coding agent, so the code an agent writes gets checked before it ships.

- Site: [aplosec.si](https://aplosec.si)
- Method: every finding comes with a working proof, not a pattern match.

<br/>

## `// 02. Security Research`

Vulnerabilities found and disclosed to maintainers. I have public credit for 543 published CVEs as of December 15, 2026, after deduplicating the [AploSec disclosure ledger](https://aplosec.si/disclosures/), the [researcher index](https://cve.dottorbox.it/en/cve-researchers-leaderboard/zachariah-mithani), and newly published CVE records. A selection that is fixed upstream:

| ID | Target | Type | Fixed in |
| :-- | :-- | :-- | :-- |
| [**CVE-2026-122131**](https://www.cve.org/CVERecord?id=CVE-2026-122131) | `joi` | Prototype replacement | `17.13.9`, `18.3.1` |
| [**CVE-2026-115728**](https://www.cve.org/CVERecord?id=CVE-2026-115728) | `@hapi/content` | ReDoS via `Content.disposition()` | `6.0.3` |
| [**CVE-2026-122233**](https://www.cve.org/CVERecord?id=CVE-2026-122233) | FrankenPHP | Cross-request response header leak (worker mode) | `1.13.4` |
| [**CVE-2026-122235**](https://www.cve.org/CVERecord?id=CVE-2026-122235) | Jan | Workspace guard bypass via dangling symlink | `0.8.8` |
| [**CVE-2026-130384**](https://www.cve.org/CVERecord?id=CVE-2026-130384) | Zammad | Missing authorization, shared ticket draft deletion | `7.2.3` |
| [**CVE-2026-115729**](https://www.cve.org/CVERecord?id=CVE-2026-115729) | `@pdfme/common` | SSRF via `isUrlSafeToFetch` bypass | `6.2.6` |
| [**CVE-2026-115750**](https://www.cve.org/CVERecord?id=CVE-2026-115750) | `mcp-from-openapi` | Credential leak via cross-origin redirect | `2.9.0` |
| [**CVE-2026-115751**](https://www.cve.org/CVERecord?id=CVE-2026-115751) | `mcp-from-openapi` | SSRF `blockedHosts` bypass (trailing dot) | `2.9.0` |
| [**CVE-2026-115752**](https://www.cve.org/CVERecord?id=CVE-2026-115752) | Signal K Server | SSRF via App Store `appIcon` | `2.34.0` |
| [**CVE-2026-122234**](https://www.cve.org/CVERecord?id=CVE-2026-122234) | `jsondiffpatch` | XSS in HTML formatters | `0.7.7` |
| [**CVE-2026-114665**](https://www.cve.org/CVERecord?id=CVE-2026-114665) | Goploy | Symlink-following arbitrary file read | `1.18.1` |
| [**CVE-2026-145808**](https://www.cve.org/CVERecord?id=CVE-2026-145808) | `transformers` | Model pin bypass via `/load_model` | `5.25.0` |
| [**CVE-2026-140423**](https://www.cve.org/CVERecord?id=CVE-2026-140423) | Haraka | Authentication-Results header injection via SMTP AUTH username | `3.4.2` |
| [**CVE-2026-110634**](https://www.cve.org/CVERecord?id=CVE-2026-110634) | `git-diff` | OS command injection | `2.0.7` |
| [**CVE-2026-110635**](https://www.cve.org/CVERecord?id=CVE-2026-110635) | `webp-converter` | OS command injection | `3.0.0` |
| [**CVE-2026-146574**](https://www.cve.org/CVERecord?id=CVE-2026-146574) | LastSignal | Recovery code exposed via magic-link sign-in | `1.2.0` |
| [**CVE-2026-146575**](https://www.cve.org/CVERecord?id=CVE-2026-146575) | Wallos | IDOR in subscription add | `5.13.1` |
| [**CVE-2026-146576**](https://www.cve.org/CVERecord?id=CVE-2026-146576) | Budget Board | SSRF via SimpleFin token | `3.9.4` |
| [**CVE-2026-146577**](https://www.cve.org/CVERecord?id=CVE-2026-146577) | Bar Assistant | SSRF via image upload and cocktail import | `6.16.0` |
| [**CVE-2026-146578**](https://www.cve.org/CVERecord?id=CVE-2026-146578) | Buggregator Trap | Cross-site WebSocket hijacking | `1.26.0` |
| [**CVE-2026-146579**](https://www.cve.org/CVERecord?id=CVE-2026-146579) | `@feathersjs/authentication-oauth` | Open redirect leaking OAuth token | `5.0.53` |
| [**CVE-2026-146653**](https://www.cve.org/CVERecord?id=CVE-2026-146653) | Skipper | Missing authentication in swarm gossip | `0.29.0` |

Full list: [aplosec.si](https://aplosec.si)

<br/>

<br/>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0a0b,55:5a1f10,100:ff5a36&height=120&section=footer" width="100%" />

</div>
