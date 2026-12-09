<div align="center">

<img src="docs/img/logo.png" width="88" alt="PenFlow logo" />

# PenFlow

**One engagement, one workspace, one source of truth.**

A workspace for pentest engagements that runs entirely in your browser:<br />
bring together what your tools find and what you document, up to the report.<br />
No backend, no network requests: your data never leaves your browser.

[![Release](https://img.shields.io/github/v/release/apiraces-hiberuscom/penflow?style=flat-square&color=2672cc&label=release)](https://github.com/apiraces-hiberuscom/penflow/releases/latest)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-2672cc?style=flat-square)](LICENSE)
[![Network requests: none](https://img.shields.io/badge/network_requests-none-2e7d32?style=flat-square)](#privacy)
[![Works offline](https://img.shields.io/badge/works-offline-2e7d32?style=flat-square)](#four-ways-to-use-it)
[![Languages](https://img.shields.io/badge/languages-EN_%C2%B7_ES_%C2%B7_DE_%C2%B7_FR_%C2%B7_RU-6b6b6b?style=flat-square)](#what-it-does-today)

### [Open the live demo »](https://apiraces-hiberuscom.github.io/penflow/)

[Download the portable copy](https://github.com/apiraces-hiberuscom/penflow/releases/latest) ·
[Install it as an app](#install-it-as-an-app)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/overview-dark.png" />
  <img src="docs/img/overview-light.png" alt="PenFlow overview of an engagement: its summary, what is pending before delivery and recent activity" width="100%" />
</picture>

</div>

<br />

> [!NOTE]
> **Before 1.0.** PenFlow started from [vnmap](https://github.com/apiraces-hiberuscom/vnmap), by
> the same author, and now covers an engagement from scope to report. From 0.107.0 the format of the
> saved data is fixed: every later version, up to 2.0, opens what an earlier one saved (see
> [Roadmap](#roadmap)).

## Why PenFlow

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🔒 Private by design</h3>
      No backend and no network requests. Engagement data is kept in your browser, and a strict
      Content Security Policy makes sure nothing is sent anywhere.
    </td>
    <td width="33%" valign="top">
      <h3>🧭 Human in the loop</h3>
      Tool output becomes candidates you review, never confirmed findings on its own. Inferences are
      shown as inferences, with where every piece of data came from.
    </td>
    <td width="33%" valign="top">
      <h3>📦 Works anywhere</h3>
      Online, installed as an app, or as a portable copy on a test machine inside the client's
      network with no internet. Nothing to install but a browser.
    </td>
  </tr>
</table>

## What it does today

<table>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/img/map-dark.png" />
        <img src="docs/img/map-light.png" alt="Host map grouped by subnet, coloured by risk" />
      </picture>
      <p align="center"><b>Network map</b><br /><sub>By subnet, system, device, topology or relations. Colour is risk, size is open ports.</sub></p>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/img/findings-dark.png" />
        <img src="docs/img/findings-light.png" alt="Findings sorted by severity, with their triage status" />
      </picture>
      <p align="center"><b>Findings</b><br /><sub>Built-in rules, each with why it matters and a triage status.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/img/host-dark.png" />
        <img src="docs/img/host-light.png" alt="Host panel with its risk, findings, ports and notes" />
      </picture>
      <p align="center"><b>Every host in detail</b><br /><sub>Risk and why, findings, ports, services, scripts, tags and notes.</sub></p>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/img/notes-dark.png" />
        <img src="docs/img/notes-light.png" alt="A note read and written in place, with links to an asset and a finding" />
      </picture>
      <p align="center"><b>Notes as a notebook</b><br /><sub>Read and write in the same place, and link findings, assets and other notes with [[.</sub></p>
    </td>
  </tr>
</table>

- **Engagement summary** on Overview: client, status, dates and days to delivery, assets in and out
  of scope, findings and candidates to triage, methodology progress, a list of what is pending
  before delivery (checklist items still open among them) with a link to each place, the
  recent activity and a way to the network analysis. A folded quality panel at its foot measures
  the pentest itself: false positives, validated findings, evidence, reviewed assets, controls with
  a result, mean time to remediate and regressions, each saying what it counts and what data is
  missing.
- **Attack chains:** join findings, in the order of the attack, into a chain with its impact and a
  note per step, drawn as a simple flow. Its severity is yours, with a reason; the most severe step
  is shown as a reference only. The report tells the attack narrative before the detailed
  findings, each step linked to its finding.
- **Findings you document**, apart from what tools detect: a card in sections (affected assets,
  services and locations, description, impact, reproduction and remediation in safe Markdown),
  stable references such as `PF-001`, a CVSS 3.1 and 4.0 calculator whose score sets the
  severity, the CWE catalogue of MITRE bundled for offline search, attack taxonomies beside it
  (CAPEC patterns proposed from the CWEs of the finding, ATT&CK Enterprise techniques narrowed by
  tactic down to sub-techniques, and OWASP references: the two Top 10 categories with a short line
  of our own, ASVS and WSTG identifiers written by hand — the catalogues travel in the
  application and are never downloaded), a library of finding
  templates (97 built in, in English, Spanish, German, French and Russian, offered in the
  language of your reports, plus your own), statuses from draft to confirmed, a validation apart from the status (suspected, validated,
  exploitable, not reproducible) with a confidence and the level of testing, structured
  reproduction steps, search, filters and bulk
  actions, and warnings before delivery (no evidence, no remediation, out of scope, possible
  duplicate). Create a retest that carries the confirmed findings to a new engagement, then give
  each one its result (remediated, partially remediated, not remediated, risk accepted) with a
  date, a note and evidence of the retest, compare it with the original side by side and deliver
  the retest section of the report. A later scan that still sees a finding marked remediated is
  pointed out; the status never changes on its own.
- **Permissions matrix** in the card of an API or web application: who should be able to do what
  (rows: endpoints, operations, properties) against who could really do it (columns: roles and
  test accounts). Each cell holds the expected and the observed side; one that disagrees proposes
  the finding that documents it (CWE-639, CWE-285) and the summary counts the ones still without
  a finding. PenFlow runs no request: you write what you observed. Rows come from the hand or from
  the `api` and `url` assets of the inventory; the matrix goes out and comes back as CSV.
- **Next step, always in sight**: the Overview proposes the one thing to do next (define the scope,
  import, triage, add evidence, document, deliver) and shows the stage of the engagement. Press
  `?` for the keyboard shortcuts: `g c` goes to the candidates, `j`/`k`/`x` pick them, `p`
  promotes and `d` dismisses, `Ctrl+S` saves a finding, `Shift+N` starts a note.
- **Search the whole engagement** from the top bar (`/`): assets, findings, evidence, notes and
  checklist items next to hosts, ports, candidates and script output, each with the terms of its
  own list (`severity:high`, `kind:url`, `port:445`…), and open any result where it lives.
- **One filter bar in every list**, right under its heading: search, the filters in use as chips
  that come off with ×, «+ Filter» for the rest, and the view and the count on the right. Each row
  shows one action; the others wait under «⋯».
- **Triage of candidates**: what the rules detect waits in Findings › Candidates, grouped by rule or
  by asset. Tick groups or single candidates and, all at once, promote them to one new finding
  (written in a side panel, without leaving the list), add
  them to a finding you already have, dismiss them with a reason (false positive, duplicate, out of
  scope, not relevant) or put them back to new; the last change can be undone. A candidate keeps
  its decision when the scan is loaded again, says when the last scan of that place no longer
  reports it and in how many scans it was seen, and nothing is ever confirmed on its own. False
  positives and duplicates leave the risk score of their host.
- **Evidence** with its SHA-256: drop, choose or paste screenshots, logs, HTTP exchanges and files,
  link them to findings and assets, mark the relevant lines of a text, and check their integrity.
  The type is told by the content; only checked images are shown, and SVG, HTML and PDF never
  render. Files are kept once per content, encrypted with the engagement. Image metadata (EXIF,
  location, device) is removed when an image is added, and a screenshot can be **redacted**:
  opaque boxes and a crop make a new PNG copy, the original is kept, and the report uses the
  redacted one.
- **Methodologies and checklists**: twelve built-in methodologies in English and Spanish (the
  generic NIST SP 800-115 phases, external and internal networks, Active Directory, web, API,
  mobile, cloud and IAM, containers and Kubernetes, identity, TLS and cryptography, resilience,
  and secure systems and network configuration), with public identifiers as references. Follow
  them as a checklist by phases with its progress, take notes, mark what does not apply, record
  whether each control passed, failed or could not be evaluated, and add findings, evidence and
  assets. The Purple team panel records one ATT&CK technique at a time: event, SIEM arrival, alert,
  identified user and asset, and response, with “not recorded” kept distinct from no. The report
  includes a table of those observations. Updating to a new version of a methodology keeps the
  work done. Write your own in the Library and move them between browsers in a file.
- **Threat model**: the **Threats** tab of Methodology lists the threats of the engagement with
  their STRIDE category, the asset or flow they affect, the scenario, the expected control and the
  test that verifies it. Start from the built-in templates for web applications, APIs and
  multi-tenant SaaS. The test is a checklist item, so the result shown is the one of that control;
  a threat without a test or without a result is a coverage gap the summary points out. Mark the
  trust zone of your assets to filter by it, create a finding from a threat, and print the model
  in the report.
- **Notes as a notebook**: meeting notes, test accounts given by the client and observations that
  are not findings, with a title and tags, listed beside the open note. A note reads formatted and
  is written in the same place: only the line you are on shows its Markdown, and task boxes tick
  with a click. Type `[[` to link a finding, an asset or another note; the links of a note are the
  ones its text holds, Ctrl+click opens them, and asset and finding cards show each note that
  mentions them with the sentence where it does. Notes save themselves and start from a template.
  A note can be marked as holding credentials only in an engagement with a passphrase, and such notes stay
  out of packages without a passphrase. Notes never go to a report.
- **Take notes like in Obsidian and leave with the report done.** From a note, one click turns a
  section or a selection into a finding (its assets and evidence included, and the note links
  back), a code block into text evidence with its SHA-256, and a selected secret into a credential
  of an engagement with a passphrase, leaving `[[PF-001]]`, `[[EV-001]]` or `[[CR-001]]` in its place.
  `[[` also links evidence and credentials.
- **Credentials and secrets** found during the engagement, in Findings › Credentials: passwords,
  hashes, tickets, tokens and keys, whose they are, where they came from, where they were tried
  and what they opened. Valid on two assets or more marks them as reused. Only in engagements
  with a passphrase, hidden until you ask, never in the activity, the search, a CSV or a package without
  a passphrase; the report counts them by kind.
- **Organised by engagement.** The sidebar follows the work: Overview, then Prepare (Scope,
  Methodology), Execute (Import, Notes, Assets, Findings, Evidence), Deliver (Reports) and Manage (Engagement settings). Save and
  encryption state are always visible in the header.
- **Audit profiles.** Say what kind of work an engagement is when you create it (Web and API,
  Internal infrastructure, External perimeter, Cloud, Code and supply chain, Purple team or
  Complete) and the sidebar and tabs show what that work needs: a web engagement leaves out the
  network analysis. Anything that holds data is always shown, **Show
  everything** in the sidebar and the search box reach the rest, and the methodologies and import
  formats of the profile come first. Change it at any time in the engagement settings.
- **Less on screen by default.** The rarely used parts are one click away instead of a tab each.
  Every mode of the network analysis (summary, hosts, ports, map, port matrix, software and scan
  comparison) is in one row of tabs. Old links still open the same place.
- **Import centre** for nmap (XML, grepable and normal), masscan (XML, list and JSON), Nuclei
  (JSON lines, `-jsonl`), Burp Suite (issues XML), OWASP ZAP (traditional XML or JSON), Nessus
  (`.nessus` v2), OpenVAS / Greenbone (XML report), testssl.sh (JSON) and sslscan (XML), ffuf and
  feroxbuster (JSON), SARIF (Semgrep, Gitleaks, Checkov, Trivy…),
  Trivy JSON and OWASP Dependency-Check (JSON or XML) results, CycloneDX and SPDX SBOMs, and any
  other CSV:
  drop the files, choose them or paste the output and see what was understood before anything is
  added. Each tool has its card, with what it brings and how to get its file. It counts the new and existing assets, services and hosts outside the scope, warns about a
  file already imported, and keeps the history of each import, with its hash and original copy,
  which you can undo. Results are merged by IP address; each host keeps its names, operating
  system, MAC address and network card maker. Files of up to 500 MB.
- **Nuclei detections are candidates**, never findings: each result lands in the triage with the
  template, the severity Nuclei gave (and the suggested one), where it matched, its references,
  CVE, CWE and CVSS, what it extracted and the curl command as text to copy (never run).
  Informative ones are folded. HTTP requests and responses are kept only if you ask for them at
  import, and become evidence when you document the detection as a finding. Reimporting keeps
  every decision; results that only name a host are kept on a host by that name.
- **Burp Suite issues** (Report issues, XML) land in the same triage: the confidence Burp gave
  (Certain, Firm, Tentative) is shown on each candidate, the HTML of its descriptions becomes plain
  text, and the base64 requests and responses are decoded only if you ask for them at import. One
  issue type on two parameters is two candidates; a later export of the same engagement keeps every
  decision.
- **OWASP ZAP alerts** (traditional XML or JSON, "plus" variants included) land in the same
  triage, one candidate per alert and site with its places listed, or one per place if you choose
  so in the preview. ZAP writes no IP addresses: a site is a host named by its name, and joins the
  asset of its address once nmap sees that name.
- **Nessus results** (`.nessus` v2) land in the same triage, one candidate per plugin, host, port
  and protocol, with the severity, CVE, CWE, CVSS and plugin output Nessus gave. Informative
  plugins are kept as data of each asset unless you ask for them as candidates, and the scan
  policy, which may hold credentials, is never read.
- **OpenVAS / Greenbone results** (the XML report of GVM, from OpenVAS 8 on) land in the same
  triage, one candidate per NVT, host, port and protocol, with the threat, CVE, CVSS and what the
  NVT saw. The quality of detection (QoD) is shown as confidence, and results under 70 % are
  hidden until you ask for them, as in Greenbone. Log results are kept as data of each asset.
- **TLS and web content**: testssl.sh and sslscan fill the same TLS cards as nmap's scripts, and
  their own checks (Heartbleed, ROBOT, insecure renegotiation…) arrive as candidates, never twice.
  Every path ffuf or feroxbuster found is listed on the web port of its asset; exposed files (`.git`,
  `.env`, backups) and reachable administration paths become candidates.
- **Code and configuration results** (SARIF) land in the same triage, one candidate per result
  on its repository, with file and line, the tool and a suggested severity. Repositories are assets
  of their own, never hosts of the network views; suppressed results arrive dismissed, and secrets
  are masked, with no copy of the original kept unless the engagement is encrypted.
- **Vulnerable dependencies and images** (Trivy JSON of an image, a file system or a repository,
  and OWASP Dependency-Check in JSON or XML) land in the same triage, one candidate per
  vulnerability and package, with the installed and fixed version, CVE, CWE and CVSS; the suggested
  severity comes from the CVSS. The same CVE in the same package and version found by both tools is
  one candidate that names them both. Container images are assets of their own, never hosts of the
  network views; Trivy misconfigurations and secrets are read too, secrets masked.
- **Software bills of materials** (CycloneDX JSON or XML 1.4–1.6, SPDX JSON 2.2–2.3): the
  components of the repository or image, with version, package URL, license, supplier and whether
  each is a direct or transitive dependency, in a Components tab of the asset with search and
  filters. The vulnerabilities a CycloneDX lists join the triage as candidates, and with the local
  CVE base on, components with a CPE it covers become potential candidates too.
- **Any CSV** (a tool without its own importer, or an inventory from the client): map its columns
  to asset, port, title, severity, CVE, CVSS and more, from suggestions, and choose what each
  severity value means; nothing ambiguous is guessed. Rows with a title become candidates, the rest
  assets and services. Save the mapping as a profile and the next file of that tool is mapped for
  you.
- **Asset inventory**: every host, domain, URL, application, API or cloud resource once, added by
  hand or by an import, with its scope status, services, pending detections, review and the tools
  that saw it. Merge assets that are the same and separate them again without losing anything.
  Each asset has a card with its services, findings, evidence, candidates and the history of every
  import,
  and every observed value tells which import it comes from. State the **context** of each asset:
  owner, environment, exposure (Internet, DMZ, internal, third party or unknown), technologies and
  relations to other assets (resolves to, hosts, depends on); names that suggest a relation are
  offered, never assumed. **Compare** the inventory with the previous engagement of the client to
  see what is new, what changed (ports, versions, exposure) and what was not observed this time.
- **Network analysis** under Assets › Network: summary, hosts, ports, map, port matrix, software
  and scan comparison. Explainable risk and priority per host (an aid to prioritise, not a
  replacement for the severity of findings), coverage, correlations and an inventory of
  products and versions. A host opens its asset card from any of them.
- **Known vulnerabilities** from the `vulners` script or from a CVE base you import (NVD JSON 2.0),
  with known exploitation (CISA KEV) and EPSS scores (FIRST) from files you import, on candidates,
  findings, hosts and the report. Nothing is looked up online.
- **The report of the engagement**, made from what you documented: cover, document control,
  executive summary, scope, methodology coverage, findings with their evidence, retest and
  appendices, in the language you choose. One self-contained HTML file (no script, images
  embedded), a Word document (DOCX) with named styles to lay your own Word template over it, a
  print layout to save it as PDF, and Markdown with its images in a ZIP. Each report is recorded in
  the activity with its SHA-256.
- **Engagement packages** (`.penflow`): the whole engagement, its evidence files and its
  activity in one file, optionally encrypted with its own passphrase and checked hash by hash when
  imported. To back up, to move work between copies of PenFlow, or to merge the work of several
  auditors: changes on one side are joined, changes on both sides are asked record by record.
- **Work as a team through git**: in Chrome and Edge, **Engagement settings › Team** links the
  engagement to a folder that is a git repository. Each auditor writes only their own encrypted file
  there, so git never meets a conflict; PenFlow watches the folder and merges your teammates' work
  as soon as your git brings it, and asks you only when two people changed the same record. PenFlow
  itself never connects to anything: your own git pulls and pushes (the tab gives you a script that
  does it every minute). Everything in the folder is encrypted with one team passphrase you share
  outside PenFlow.
- **A copy on your disk**: in Chrome and Edge, link the engagement to a `.penflow` file and PenFlow
  keeps it up to date by itself, encrypted if the engagement is. In other browsers the Overview
  reminds you to export the package after a week or 50 changes.
- **Remediation with the client, without a server**: from Reports, send the client a self-contained
  HTML page that opens offline in their browser, in the language of the report and with the
  findings you choose (description, impact and remediation as plain text; never evidence or notes).
  In it they mark each finding as remediated, in progress, risk accepted or not applicable, with a
  date and a comment, and download a small response file to send back. Import it in Reports: it is
  checked whole, shown before being applied and kept apart from the remediation you verified in the
  retest, as what the client states. In Findings, a mark and a search term (`client:remediated`)
  tell you what to retest first. The page makes no request at all, and can be protected with a
  passphrase so that nothing of the engagement travels in clear.
- **Report templates**: full technical, executive and retest built in, and your own in the Library
  with your sections and order, logo, accent colour, introduction and notices. Export and import
  them as JSON.
- **Data exports** in CSV and JSON for other tools, below the report of the engagement: your
  findings, the assets and their services, target lists and the data of the scans (hosts, ports and
  candidates, limited to the network filters if you want). Whatever you write is always shown as
  text, never as HTML.
- **Home**, the panel of every engagement: the active ones with their methodology progress and
  next date, the open critical and high findings of all of them and the recent activity, each
  leading back to where it lives. A locked encrypted engagement shows only its alias. The first
  visit opens on a welcome with **Create engagement** and **Try with sample data**, an engagement of
  synthetic data only. The online demo opens first on a page that tells why PenFlow is different:
  a live count of the requests the page made to other servers (0, checked by your own browser)
  and real screenshots of an engagement from scope to report; **Try with sample data** there opens
  the same example engagement.
- **Engagements with their details**: client, type, status, dates, reference and team. Find them
  by name, reference or client, filter by status, type or client, and sort by activity, name or due
  date. Each new engagement asks you to confirm you are authorised to test it.
- **Structured scope** with inclusions and exclusions (an exclusion always wins), revisions you can
  compare, restrictions and time windows, and target lists for nmap `-iL` and `--excludefile`.
  Paste several lines into the value field to add them all at once.
  Scope checks never resolve names. Hosts and services outside it are marked in every view and in
  reports, and target lists always leave the exclusions out. Copy the hosts of a table or an
  inventory row as a target list, one per line, without those outside the scope.
- **Rules of engagement**, optional and folded away in the Scope view: who authorizes each entry,
  escalation contacts with their hours, how to stop testing at once, request and concurrency
  limits, whether destructive tests and social engineering are allowed, the levels of testing
  allowed, the personal data policy, the third parties involved and the test sources (the
  addresses, networks or machines you test from). They are saved in the scope
  revisions and go to the report. The stop procedure is one click away in the header of every
  view, and a finding tested at a level the rules do not allow says so. Nothing is ever blocked.
- **Engagement data for other tools**, in Reports: the findings you documented as CSV or a
  documented JSON, the assets and their services as CSV or JSON, and target lists for `nmap -iL`
  that keep to the scope. CSV cells never run as spreadsheet formulas.
- **Activity** of each engagement: what changed, who and when, filterable and linked to where it
  happened. It never keeps the scope, notes or imported content.
- **Clients**, with sector, notes and contacts: search them, archive them and see each client's
  engagements on its sheet. They are kept unencrypted in this browser, and the view says so; the
  client of an engagement with a passphrase is kept inside it.
- **Encrypted by default.** Every engagement is stored encrypted (AES-256-GCM) with nothing to
  set up: its key is wrapped by a key of this browser that the page can use but never read. The
  padlock in the header says so and what it covers: it keeps the data unreadable in the browser
  storage, but not from whoever copies the whole browser profile. Engagements kept in clear by an
  earlier version are encrypted when you open them.
- **One auditor passphrase** for every engagement, in Settings: a copy of the browser profile can
  no longer open them, and every engagement can keep credentials and secrets. PenFlow asks for it
  once when it opens (**Unlock PenFlow**), and **Lock** closes them all. A recovery code is offered
  when you set it, shown once, to set a new passphrase if you forget it; without passphrase and
  code, the engagements it protects cannot be recovered. “Set a passphrase” in credentials and
  notes offers it without leaving the view.
- **A passphrase per engagement** instead (PBKDF2-SHA-256 with 600 000 iterations), from its
  settings or when it is created: then a copy of the profile cannot open it either, and
  credentials and secrets can be kept. Only the alias you choose is shown while
  it is locked, and there is no recovery if the passphrase is forgotten. **Lock** it from the
  header at any time; it locks by itself after 15 minutes without activity (5 to 120 in Settings).
  Its retest, its copies and the packages you import can be encrypted too, each with its own
  passphrase.
- **Storage** in Settings: how much this browser keeps, persistent storage, the files of each
  engagement, and emptying the trash or the original copies of imports of the open one. **Erase
  all data** removes every engagement (encrypted ones too), client, library item, file and
  preference from this browser at once, after you type a confirmation word; it cannot be undone.
- **Archive or delete any engagement**, the open one and the only one included, from the list of
  engagements or from its settings. Deleting asks you to type its name.
- **Your profile and preferences**, kept in this browser: display name, interface and report
  language, theme, evidence size limit and image metadata removal, in **Settings**.
- **Five languages** (English, Español, Deutsch, Français, Русский), light, dark and high contrast
  themes, and keyboard and screen reader support.

## Quick guide: from an empty engagement to the report

The path most engagements follow. Every step is optional except the first one, and what you skip
is shown as missing rather than guessed.

1. **Create the engagement.** In **Engagements › New engagement**, give it a name, a profile
   (web and API, internal, external, cloud, code, purple team or complete), the client and dates,
   and confirm the authorized use. It is stored encrypted in this browser from the start; for real
   work, also give it a passphrase in **Engagement settings › General › Set a passphrase**.
2. **Define the scope.** In **Scope**, add what you may test and what is excluded (networks, IPs,
   domains, URLs), the rules of engagement and the stop contact, then **Save the scope**.
3. **Pick a methodology.** In **Methodology › Add methodology**, choose the checklist for the job;
   mark each control's status and result as you test.
4. **Import your tools.** Drop the output of Nmap, Nuclei, Burp, ZAP, Nessus, testssl.sh and the
   others in **Import**. Check the preview before confirming: what is out of scope and how many
   hosts and detections come in. The original file is kept.
5. **Take notes while you work.** In **Notes**, write as in a notebook: `[[` links an asset, a
   finding, an evidence or another note; code blocks keep commands and output. Select text and use
   **Turn into** to create a finding, save evidence or store a credential (engagements with a
   passphrase only) without copying anything twice.
6. **Triage and document.** In **Findings › Candidates**, dismiss false positives and promote what
   is real. Complete each finding (severity and CVSS, CWE, description, impact, steps, remediation,
   affected assets and evidence), or start from a template of the library.
7. **Write the report.** In **Reports**, choose the template and language, go through the index
   (report details, executive summary, limitations, the parts to include) and review **Before
   delivering**. Click a title in the preview to edit that part. Download HTML, Word or Markdown,
   or print to PDF.
8. **Close the loop.** Send the client the **Client remediation** page and apply their answer;
   later, a retest copy of the engagement checks what was fixed.
9. **Keep and move it.** **Engagement settings › Package and archive › Export package** saves the
   whole engagement (encrypted if you choose) to open in another copy of PenFlow; archive it when
   you are done, delete it from its settings, or erase all PenFlow data in **Settings › Storage**.

Press <kbd>?</kbd> anywhere (outside a text field) for the keyboard shortcuts.

## Roadmap

**1.0** is out: the whole application used on real engagements from scope to report, and a short
user guide. The format of the saved data and of packages is already fixed:
from 0.107.0 up to 2.0, every version opens what an earlier one saved, and a package made by a later
version opens with a warning. After that, new features come only when real use
asks for them; all of them in the browser and without network.

## Four ways to use it

| Way                                                                  | Best for                                                    | Needs                                    |
| -------------------------------------------------------------------- | ----------------------------------------------------------- | ---------------------------------------- |
| 🌐 **[Online demo](https://apiraces-hiberuscom.github.io/penflow/)** | Trying it, with test data only                              | A browser                                |
| 💻 **[Installed app](#install-it-as-an-app)**                        | Opening it like any other app, also offline                 | Chrome or Edge                           |
| 📦 **[Portable copy](#portable-copy)**                               | A computer with no internet, such as a test machine on site | A browser (and `python3` on Linux/macOS) |
| 🐳 **[Container](#run-it-in-a-container)**                           | Serving it from your own machine or network                 | Docker, and HTTPS outside `localhost`    |

> [!WARNING]
> The online demo shares its web address with other demos of the same GitHub account. Use it with
> test data only; for real engagements, use the portable copy or the app installed from it.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/offline-dark.png" />
    <img src="docs/img/offline-light.png" alt="The «Use offline» panel: install as an app, download the portable copy, move projects" width="80%" />
  </picture>
  <p><sub>Everything is one click away from <b>Use offline</b>, in the sidebar footer.</sub></p>
</div>

### Install it as an app

In Chrome or Edge, open a running portable copy (or the
[demo](https://apiraces-hiberuscom.github.io/penflow/)) and choose **Use offline › Install**, or
the install icon in the address bar. The app opens in its own window and works without a
connection. When a new version is available, it tells you, and updates only when you accept, after
saving your work.

> [!NOTE]
> Firefox on the desktop cannot install web apps: use the portable copy. In Safari on macOS, use
> **File › Add to Dock**.

### Portable copy

Download `penflow-<version>-portable.zip` and `SHA256SUMS` from the
[latest release](https://github.com/apiraces-hiberuscom/penflow/releases/latest).

<details open>
<summary><b>Windows</b></summary>
<br />

1. **Unblock the ZIP**, since it came from the internet: right-click it › **Properties** › tick
   **Unblock** › **OK**. Or, in PowerShell:
   ```powershell
   Unblock-File .\penflow-*-portable.zip
   ```
2. Extract it and open the `penflow-<version>` folder.
3. Double-click **`penflow.cmd`**.

It uses the PowerShell that comes with Windows, needs no administrator rights and does not change
the system execution policy: it only bypasses it for that one process.

</details>

<details open>
<summary><b>Linux and macOS</b></summary>
<br />

```bash
unzip penflow-*-portable.zip
./penflow-*/penflow.sh
```

It needs `python3`, which most systems have. Without it, the launcher explains how to serve the
`app/` folder with any static web server.

</details>

<details>
<summary><b>What the launcher does</b></summary>
<br />

- Serves the `app/` folder at <http://127.0.0.1:47821/>, on that computer only: it is not
  reachable from the network.
- Opens your default browser there, and stops with `Ctrl+C` or by closing its window.
- Answers only `GET` and `HEAD` for files inside `app/`: no directory listing, nothing outside.
- Downloads nothing, writes nothing outside its folder and needs no administrator rights.

If port 47821 is in use, it stops and says so. `--port <n>` chooses another one, but each address
has its own data store (see below), so keep using the same port.

</details>

### Verify the download

Compare the SHA-256 of the ZIP with the one in `SHA256SUMS`:

```powershell
# Windows (PowerShell): the hash must match the one in SHA256SUMS
Get-FileHash .\penflow-*-portable.zip -Algorithm SHA256
```

```bash
sha256sum -c SHA256SUMS         # Linux
shasum -a 256 -c SHA256SUMS     # macOS
```

### Run it in a container

Each release carries `penflow-<version>-docker.zip` (listed in `SHA256SUMS` too): the build made
for a container, with a Dockerfile that serves it through an unprivileged nginx, read only, on port
8080 and with the security headers of the application. The image keeps no engagement data:
everything stays in each browser, as in any copy.

```bash
unzip penflow-<version>-docker.zip && cd penflow-<version>-docker
docker build -t penflow .
docker compose up -d            # http://127.0.0.1:8080
```

To reach it from other machines, publish it through an HTTPS reverse proxy you already run: on
plain HTTP outside `localhost` the browser turns off the installation as an app and the
encryption of engagements.

### Moving work between copies

Data is saved in the browser, and browsers keep it separately for each address. The demo and the
portable copy (and the portable copy on another port) do not see each other's data. To move an
engagement, open **Engagement settings › Package and archive** and use **Export package** in one
copy and **Import a package** in the other (a package dropped in Import is recognised too). JSON
files of earlier versions, and those exported from vnmap, can be imported too.

### Working as a team

1. Create an empty private repository on your team's git server and clone it.
2. In PenFlow, open **Engagement settings › Team**, choose that folder and start the team folder
   with a team passphrase (one for the whole folder, different from your own).
3. Push it, and give your teammates the repository and the passphrase outside PenFlow.
4. Each teammate clones the repository, chooses the folder in **Engagement settings › Team** and
   types the passphrase: the engagement opens in their browser.
5. Keep the folder in sync with `git pull --rebase` and `git push`, or leave running the script
   the tab shows (sh or PowerShell). PenFlow merges what arrives; conflicts wait in the Team tab.

Git keeps its history for ever, even what you delete later: the folder is always encrypted, but
choose who can read the repository as you would for the engagement itself.

## Privacy

- **No network requests.** Everything is parsed and stored in your browser. A strict Content
  Security Policy (`connect-src 'none'`) enforces it: the page cannot send your data anywhere.
- **Imported content is always shown as text**, never interpreted as HTML: banners, script output
  and tool reports are written by the systems under test.
- **It never runs tools or commands.** It only reads the files you give it. A team folder is
  synced by your own git, never by PenFlow, and PenFlow only reads the files of `.git`.
- **Transparent build.** This repository publishes the application exactly as it runs: the
  JavaScript in the [`gh-pages`](https://github.com/apiraces-hiberuscom/penflow/tree/gh-pages)
  branch and in each release is minified, not obfuscated. The source code is kept in a separate
  repository.

## Responsible use

> [!IMPORTANT]
> Test only systems you own or are explicitly authorized to assess. Scanning or attacking systems
> without permission can be illegal.

PenFlow is an independent project. It is not affiliated with or endorsed by the Nmap Project or by
the makers of any other tool it reads.

## Problems and suggestions

Open an [issue](https://github.com/apiraces-hiberuscom/penflow/issues). If something was hard to
use, the [«Something was hard to use» form](https://github.com/apiraces-hiberuscom/penflow/issues/new?template=friction.yml)
asks for the profile, the view and what got in the way; the online demo links to it from Home.
PenFlow has no telemetry, so this is how we learn. Please do not attach real engagement data or
tool output: it describes someone's systems.

---

<div align="center">
<sub>Created by <b>Alejandro Piraces Perez</b> · Released under the <a href="LICENSE">Apache License 2.0</a> (keep the <a href="NOTICE">NOTICE</a> attribution)<br />
<a href="https://www.linkedin.com/in/alejandropiraces/">LinkedIn</a> · <a href="https://buymeacoffee.com/pi_ra">Buy me a coffee</a></sub>
</div>
