<p align="center">
  <img src="assets/header@2x.png" width="1280" alt="Wasaf Abbasi — Open-source tools for endpoint, PKI, patching and IT-Grundschutz" />
</p>

# Wasaf Abbasi

Senior System Engineer focused on endpoint management (Intune/Entra), PKI, patch and vulnerability management, and SRE. I build open-source tools for admins.

[**Website**](https://abbasi26.github.io/) · [**Writing**](https://abbasi26.github.io/posts/) · [**RSS**](https://abbasi26.github.io/index.xml)

## Evaluate a tool offline

Pick a question below and start with the fictional demo in the linked project.
Before a pilot, record the input, the expected finding and who can act on it.
Check one known exception and one missing data source. If the report cannot
explain the difference, keep it out of an automated decision.

| Question | Pilot evidence |
| --- | --- |
| Can we reconcile a device? | A match across the consoles and one ambiguous case for manual review |
| Can we repeat an application build? | The installer hash and package provenance from two isolated runs |
| Can we reconstruct an incident across logs? | A merged timeline with identifiers redacted and one missing log source flagged |
| Can we document Windows 11 hardening evidence? | A cited report distinguishing a verified control from an unverified mapping |
| Can we renew a certificate in time? | The expiry date, the responsible team and any gaps in collection |
| Can we justify patch priority from an inventory? | A ranked briefing showing KEV, EPSS and a version that still needs review |
| Can another engineer use the runbook? | A rehearsal report and the steps that still need a live exercise |
| Can we catch code drift against a contract? | A frozen interface contract and a rejected change that violates it |

## Start with a task

- [Compare device records in Intune, Entra ID and Defender](https://abbasi26.github.io/projects/endpoint-quorum/)
- [Build a repeatable, hash-pinned Win32 package](https://abbasi26.github.io/projects/secure-app-factory/)
- [Reconstruct a Windows incident from multiple logs](https://abbasi26.github.io/projects/logsieve/)
- [Collect Windows hardening evidence](https://abbasi26.github.io/projects/grundschutz-check/)
- [Catch certificate and CA expiry](https://abbasi26.github.io/projects/certclock/)
- [Prioritize patches for deployed versions](https://abbasi26.github.io/projects/patchorder/)
- [Check a runbook before relying on it](https://abbasi26.github.io/projects/runbook-rehearsal/)
- [Keep code aligned with a written interface contract](https://abbasi26.github.io/projects/specfreeze/)

## Open-source tools

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/Abbasi26/endpoint-quorum"><img src="assets/repo-tile-endpoint-quorum@2x.png" width="100%" alt="endpoint-quorum — Finds the devices Intune, Entra ID and Defender disagree about." /></a>
    </td>
    <td width="50%">
      <a href="https://github.com/Abbasi26/grundschutz-check"><img src="assets/repo-tile-grundschutz-check@2x.png" width="100%" alt="grundschutz-check — Windows 11 hardening evidence mapped to BSI Grundschutz requirements." /></a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/Abbasi26/secure-app-factory"><img src="assets/repo-tile-secure-app-factory@2x.png" width="100%" alt="secure-app-factory — Packages Windows apps only when the installer matches its pinned hash." /></a>
    </td>
    <td width="50%">
      <a href="https://github.com/Abbasi26/certclock"><img src="assets/repo-tile-certclock@2x.png" width="100%" alt="certclock — Catches certificates that expire with their CA, not just on their own." /></a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/Abbasi26/logsieve"><img src="assets/repo-tile-logsieve@2x.png" width="100%" alt="logsieve — One timeline from scattered Windows logs, with identifiers redacted." /></a>
    </td>
    <td width="50%">
      <a href="https://github.com/Abbasi26/patchorder"><img src="assets/repo-tile-patchorder@2x.png" width="100%" alt="patchorder — Turns a short YAML inventory into a ranked CVE patch briefing." /></a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/Abbasi26/runbook-rehearsal"><img src="assets/repo-tile-runbook-rehearsal@2x.png" width="100%" alt="runbook-rehearsal — Catches dead links, missing files and broken scripts in runbooks." /></a>
    </td>
    <td width="50%">
      <a href="https://github.com/Abbasi26/specfreeze"><img src="assets/repo-tile-specfreeze@2x.png" width="100%" alt="specfreeze — Freezes design decisions as a contract and rejects code that drifts." /></a>
    </td>
  </tr>
</table>

Eight MIT-licensed tools, each with a one-command offline demo.

### PowerShell

- [**endpoint-quorum**](https://github.com/Abbasi26/endpoint-quorum) — Finds the devices Intune, Entra ID and Defender disagree about.

- [**grundschutz-check**](https://github.com/Abbasi26/grundschutz-check) — Windows 11 hardening evidence mapped to BSI Grundschutz requirements.

- [**secure-app-factory**](https://github.com/Abbasi26/secure-app-factory) — Packages Windows apps only when the installer matches its pinned hash.

### Python

- [**certclock**](https://github.com/Abbasi26/certclock) — Catches certificates that expire with their CA, not just on their own.

- [**logsieve**](https://github.com/Abbasi26/logsieve) — One timeline from scattered Windows logs, with identifiers redacted.

- [**patchorder**](https://github.com/Abbasi26/patchorder) — Turns a short YAML inventory into a ranked CVE patch briefing.

- [**runbook-rehearsal**](https://github.com/Abbasi26/runbook-rehearsal) — Catches dead links, missing files and broken scripts in runbooks.

- [**specfreeze**](https://github.com/Abbasi26/specfreeze) — Freezes design decisions as a contract and rejects code that drifts.

## Local LLM inference (C17)

- [**Kern8**](https://github.com/Abbasi26/Kern8) — A local inference prototype with an optional loopback service and stdio MCP adapter.

## Writing

One write-up per tool: the problem it solves, a demo you can run offline, and what it deliberately doesn't do. They're at [abbasi26.github.io/posts](https://abbasi26.github.io/posts/), and the [RSS feed](https://abbasi26.github.io/index.xml) has the full text.

- [certclock: one timeline for every certificate](https://abbasi26.github.io/posts/certclock-one-timeline-for-every-certificate/)
- [endpoint-quorum: when Intune, Entra ID and Defender disagree](https://abbasi26.github.io/posts/endpoint-quorum-when-intune-entra-and-defender-disagree/)
- [grundschutz-check: Windows 11 against BSI IT-Grundschutz](https://abbasi26.github.io/posts/grundschutz-check-windows-11-against-bsi-grundschutz/)
- [logsieve: one timeline for ConfigMgr, Intune and Windows logs](https://abbasi26.github.io/posts/logsieve-one-timeline-for-configmgr-intune-and-windows-logs/)
- [patchorder: which CVEs hit the versions you run](https://abbasi26.github.io/posts/patchorder-which-cves-hit-the-versions-you-run/)
- [runbook-rehearsal: dry-run your runbooks](https://abbasi26.github.io/posts/runbook-rehearsal-dry-run-your-runbooks/)
- [secure-app-factory: pinned Win32 packaging for Intune](https://abbasi26.github.io/posts/secure-app-factory-pinned-win32-packaging-for-intune/)
- [specfreeze: freeze the interface before the model writes code](https://abbasi26.github.io/posts/specfreeze-freeze-the-interface-before-the-model-writes-code/)

## Contact

- [X](https://x.com/WasafAbbasi)
- [LinkedIn](https://www.linkedin.com/in/wasaf-abbasi-87783b25b)
