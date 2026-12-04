<div align="center">

<!-- Animated Terminal Banner -->
<a href="https://github.com/sezercixq">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=1000&color=00F5D4&center=true&vCenter=true&multiline=true&repeat=true&width=900&height=95&lines=%24+whoami+%E2%86%92+Ahmet+Faruk+SEZER+%7C+%40sezercixq;Cybersecurity+Researcher+%E2%80%A2+AppSec+%26+Security+Tooling" alt="Typing SVG" />
</a>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-AppSec%20%26%20Offensive%20Security-00F5D4?style=for-the-badge&logo=kalilinux&logoColor=0D1117&labelColor=1A1B26" alt="AppSec and Offensive Security" />
  <img src="https://img.shields.io/badge/Research-CVE%20%2F%20GHSA%20%26%20CVD-7AA2F7?style=for-the-badge&logo=opensourceinitiative&logoColor=ffffff&labelColor=1A1B26" alt="Vulnerability Research" />
  <img src="https://img.shields.io/badge/Portfolio%20%26%20Write--ups-afsezer-F7768E?style=for-the-badge&logo=readthedocs&logoColor=ffffff&labelColor=1A1B26" alt="afsezer Portfolio and Write-ups" />
</p>

</div>

---

### `>_` About Me

```bash
┌──(sezercixq㉿kali)-[~]
└─$ cat profile.json
```

```json
{
  "name": "Ahmet Faruk Sezer",
  "handle": "@sezercixq",
  "role": "Cybersecurity Researcher & Security Tool Builder",
  "focus": [
    "Application Security (AppSec)",
    "Vulnerability Research (CVE / GHSA)",
    "Client-Side Security Tooling",
    "Reverse Engineering & Binary / APK Analysis",
    "Bug Bounty Hunting & Coordinated Disclosure"
  ],
  "research": "Open-source security research, CVE/GHSA advisories & coordinated vulnerability disclosure",
  "featured_tools": [
    "dom-sentinel — Passive Chrome MV3 postMessage, DOM sink & SRI supply-chain auditor",
    "maphound — 100% local source map reconstructor & secret scanner"
  ]
}
```

---

### Featured Security Tools

<table>
  <tr>
    <td width="58%" valign="top">
      <h3><a href="https://github.com/sezercixq/dom-sentinel">DOMSentinel</a></h3>
      <p>
        A strictly passive, read-only <strong>Chrome Manifest V3 security auditor</strong> for inspecting client-side <code>postMessage</code> hygiene, dangerous DOM sinks, third-party supply-chain integrity (SRI &amp; outdated libraries), and phishing indicators.
      </p>
      <ul>
        <li><strong>MV3 Dual-World Bridge:</strong> <code>MAIN</code>-world passive telemetry hook + <code>ISOLATED</code>-world analyzer pipeline with zero page disruption.</li>
        <li><strong>Low-Noise Auditing:</strong> Explicit allowlist for dynamic tag managers/analytics, RFC 3492 Punycode decoding, and cross-origin password form detection.</li>
        <li><strong>Audit Reporting:</strong> One-click Markdown (<code>.md</code>) and JSON (<code>.json</code>) report export for GitHub issues and pentest workflows.</li>
      </ul>
      <p>
        <a href="https://github.com/sezercixq/dom-sentinel">
          <img src="https://img.shields.io/github/stars/sezercixq/dom-sentinel?style=for-the-badge&logo=github&color=00F5D4&labelColor=1A1B26" alt="DOMSentinel stars" />
        </a>
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Manifest%20V3-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=0D1117" alt="Manifest V3" />
        <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
        <img src="https://img.shields.io/badge/AppSec-7AA2F7?style=for-the-badge&logo=owasp&logoColor=white" alt="AppSec" />
        <img src="https://img.shields.io/badge/Chrome%20Extension-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome Extension" />
      </p>
    </td>
    <td width="42%" align="center" valign="middle">
      <a href="https://github.com/sezercixq/dom-sentinel">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=sezercixq&repo=dom-sentinel&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00F5D4&icon_color=7AA2F7" alt="DOMSentinel repository card" />
      </a>
    </td>
  </tr>
  <tr>
    <td width="58%" valign="top">
      <h3><a href="https://github.com/sezercixq/maphound">MapHound</a></h3>
      <p>
        A <strong>100% local Chrome extension</strong> that automatically detects and reconstructs exposed JavaScript source maps (<code>.js.map</code>) and hunts for leaked secrets, API keys, and sensitive tokens across frontend bundles — with zero external telemetry.
      </p>
      <ul>
        <li><strong>Automated Source Recovery:</strong> Reconstructs original frontend source trees directly from exposed production source maps.</li>
        <li><strong>Local Secret Hunting:</strong> Pattern-based credential &amp; token detection running completely client-side for bug bounty and AppSec triage.</li>
      </ul>
      <p>
        <a href="https://github.com/sezercixq/maphound">
          <img src="https://img.shields.io/github/stars/sezercixq/maphound?style=for-the-badge&logo=github&color=00F5D4&labelColor=1A1B26" alt="MapHound stars" />
        </a>
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Manifest%20V3-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=0D1117" alt="Manifest V3" />
        <img src="https://img.shields.io/badge/AppSec-7AA2F7?style=for-the-badge&logo=owasp&logoColor=white" alt="AppSec" />
        <img src="https://img.shields.io/badge/Chrome%20Extension-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome Extension" />
        <img src="https://img.shields.io/badge/100%25%20Local-00C853?style=for-the-badge&logo=shield&logoColor=white" alt="100% Local" />
      </p>
    </td>
    <td width="42%" align="center" valign="middle">
      <a href="https://github.com/sezercixq/maphound">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=sezercixq&repo=maphound&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00F5D4&icon_color=7AA2F7" alt="MapHound repository card" />
      </a>
    </td>
  </tr>
</table>

---

### Tech Stack & Security Tooling

<div align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Burp%20Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite" />
  <img src="https://img.shields.io/badge/Frida-EF6456?style=for-the-badge&logo=frida&logoColor=white" alt="Frida" />
  <img src="https://img.shields.io/badge/Ghidra-E11D48?style=for-the-badge&logo=gnu&logoColor=white" alt="Ghidra" />
  <img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux" />
</div>

---

### GitHub Analytics

<div align="center">
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=sezercixq&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00F5D4&icon_color=7AA2F7" alt="sezercixq GitHub stats" />
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sezercixq&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00F5D4" alt="sezercixq top languages" />
</div>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=sezercixq&theme=tokyonight&hide_border=true&background=0D1117&ring=00F5D4&fire=F7768E&currStreakLabel=7AA2F7" alt="sezercixq GitHub streak" />
</div>

---

### Contribution Graph

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sezercixq/sezercixq/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sezercixq/sezercixq/output/github-contribution-grid-snake.svg" />
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/sezercixq/sezercixq/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</div>
