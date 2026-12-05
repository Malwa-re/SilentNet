# Security Policy

## Scope

This policy applies to every repository in this malware source archive set.
It covers handling of the contents, what to do if something goes wrong, and how
to report a problem. Each repo shares the same layout and the same rules, so this
document applies verbatim across all of them.

**This is not a software project.** There is no supported build, no release
channel, and no expectation that anything here runs correctly, safely, or at all.
It is a research archive of malicious source code and the detections written
against it.

---

## What this repository contains

| Item | Description |
|---|---|
| `src/` | Malware source code, preserved as acquired. Unmodified. |
| `IOCs.md` / `iocs.json` | Indicators for this family, defanged for human use and structured for pipelines. |
| `yara/` | YARA rules for this family. See [YARA rules](#yara-rules). |
| `PoC/` | Lab-only reproductions and test harnesses used to verify observed behavior. |
| `deobfuscated/` | Analyst-cleaned versions of obfuscated scripts or components, with annotations. |
| Additional documents | Family writeups, prior analysis, vendor reports, screenshots. |
| `LICENSE` | Repository license (AGPLv3) — see [License scope](#license-scope). |

**Not present, by design:** live executables, build outputs, working droppers,
or anything intended to be run outside an isolated lab.

---

## Handling requirements

These are mandatory, not advisory.

- **Lab only.** Never build, execute, or open artifacts from this repo on a host
  that touches production, corporate, credential-bearing, or internet-routable
  networks.
- **Isolated environment.** Snapshot before every build or execution and revert
  after. Host-only or fully offline networking. Simulate C2 with INetSim or a
  sinkhole if required.
- **No distribution.** Do not share compiled artifacts, working PoCs, or
  re-obfuscated components outside the organization. References to samples are
  by hash only.
- **No improvement.** Do not fix bugs, port to new platforms, modernize, or
  otherwise make the code more functional or reusable.
- **Preserve provenance.** Do not modify `src/`. Annotations belong in
  `deobfuscated/` or the additional documents.
- **Access control.** Repository access is limited to authorized analysts.
  Treat all contents as sensitive by default and apply your organization's TLP
  and retention policy.

---

## YARA rules

Rules under `yara/` are written against the source and artifacts in this repo.
They are intended to be lifted into detection pipelines, so a bad rule can cause
real harm downstream — false positives on benign files, performance degradation
on endpoints, or detection of the wrong family. Treat them as production code
even though they live in a research archive.

### Rule conventions

- **One rule per file**, filename mirrors the rule name.
- **Naming:** `{Family}_{Behavior|Component}_{Variant}` — e.g. `LoaderX_ConfigParser_Generic`.
- **Every rule carries the full meta block** shown in the template below.
  Missing `author`, `date`, or `description` is a defect, not a nitpick.
- **`confidence`** is required and must be honest: `low`, `medium`, or `high`.
  A `low`-confidence rule shipped as `high` is a defect.
- **Cite the artifact.** Include the SHA-256 of the sample the rule was written
  against in `meta.hash` so it can be re-validated later.
- **Defang nothing in strings** — YARA matches raw bytes. Defanging applies to
  IOCs in `IOCs.md`, not to rule content.
- **`src/` is the source of truth.** Rule strings should be traceable to
  something visible in the source or a documented artifact.

### Template

Every rule in this archive follows this shape. Copy it, don't improvise.

```yara
rule Family_Behavior_Variant
{
    meta:
        description = "One sentence on what this rule detects"
        author      = "Analyst handle"
        date        = "YYYY-MM-DD"
        reference   = "Repo doc / vendor report / analysis file"
        tlp         = "CLEAR|GREEN|AMBER|RED"
        confidence  = "low|medium|high"
        mitre       = "T####"
        hash        = "SHA-256 of the reference sample"

    strings:
        $s1 = "unique string from source" ascii wide
        $h1 = { 6A 40 68 ?? ?? ?? ?? }

    condition:
        uint16(0) == 0x5A4D and 2 of them
}