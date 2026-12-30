<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="http2shell-check by CompleteTech LLC" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**CompleteTech Security** · [All checkers](https://github.com/CompleteTech-Security) · [Reference](docs/REFERENCE.md) · [Licensing](LICENSING.md) · [Security](SECURITY.md)
<!-- showcase:nav:end -->

<!-- showcase:badges:start -->
<p align="center">
  <img src="https://img.shields.io/badge/language-Python-1E3A8A" alt="Language Python">
  <img src="https://img.shields.io/badge/type-CVE%20checker-005ADD" alt="Type CVE checker">
  <a href="LICENSING.md"><img src="https://img.shields.io/badge/license-AGPL--3.0%20%7C%20commercial-64748B" alt="AGPL-3.0 or commercial license"></a>
  <a href="https://github.com/CompleteTech-Security/http2shell-check/actions/workflows/tests.yml"><img src="https://github.com/CompleteTech-Security/http2shell-check/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
</p>
<!-- showcase:badges:end -->

<!-- showcase:tagline:start -->
<!-- showcase:tagline:generated sha256=3043b862a27ecf392b7f14c87d6397451d68ef9edf20ab4561beee3255593b11 -->
<p align="center"><b>Check Brotli and runtime versions for CVE-2026-111497 (HTTP2Shell) offline, with CompleteTech LLC reports.</b></p>
<!-- showcase:tagline:end -->

---

## Quick Start

`http2shell-check` assesses reported versions and component inventories for **CVE-2026-111497**, the Google Brotli decoder vulnerability also called **HTTP2Shell** or **Node2Shell**. These names describe the same underlying flaw, and HTTP/2 is not required. It covers native Brotli, Node.js, Bun, Python Brotli and brotlicffi, Brotli4j, Envoy, Istio, and exact Debian source-package snapshots.

The standalone checker makes no network requests, imports no decoder, and sends no exploit payloads. Version comparisons are triage, not proof: exploitability is always `not_tested`, and a reported fixed version is not a verified deployed patch. Python 3.10+ runs on Windows, Linux, or macOS. There is nothing to install: the checker and its tests use only the standard library. Use `python3` where `python` is not available.

```sh
git clone https://github.com/CompleteTech-Security/http2shell-check.git
cd http2shell-check

# Assess explicit versions
python http2shell_check.py --component brotli=1.2.0 --format json
python http2shell_check.py --component python-brotli=1.2.1 --component bun=1.4.3

# Assess an inventory and write an offline HTML report
python http2shell_check.py --inventory examples/inventory.json --format html --output report.html

# Assess package metadata in the current Python environment
python collect_python.py > runtime.json
python http2shell_check.py --inventory runtime.json --format json
```

Existing output files are refused unless `--force` is given. Keep real inventories and reports outside Git. The checker also works when copied elsewhere; use `--logo approved-logo.png` to set a logo in HTML reports.

## The Report

The HTML report is one offline, script-free file. It includes an embedded logo, summary counts, prioritized component observations, evidence, unknowns, coverage gaps, remediation, branch fixes, and source links. It adapts to light and dark themes and prints cleanly. Use `--brand "Your Organization" --logo approved-logo.png` for custom branding.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/report-dark.png"><img src="docs/images/report-light.png" alt="Synthetic Brotli exposure report with component counts and evidence" width="100%"></picture>

[Open the synthetic example](docs/example-report.html). The screenshots show generated output from synthetic data; no targets were scanned. See the [narrow layout](docs/images/report-narrow.png) and [print preview](docs/images/report-print.png).

Each result has one of these statuses:

| Status | Meaning |
| --- | --- |
| `potentially_affected` | The reported version matches a verified affected interval or exact vendor package. Validate the deployed copy and input paths. |
| `fixed_version_reported` | The version meets the applicable rule. Deployed patch state and safety remain unverified. |
| `unsupported_runtime` | An older, unsupported Node.js line needs an upgrade or vendor review. This is not CVE confirmation. |
| `unknown` | Missing, disputed, qualified, custom, conflicting, or uncovered evidence needs review. |

Unknown results do not trigger exit code 1 but are prominently counted. A successful command is not a clean security assessment, and report counts are not an asset safety verdict. Each component copy is assessed separately, so a fixed result never erases an affected or unknown copy.

## Version Rules

Rules are embedded and dated **2026-10-25**. They are offline snapshots, not an automatically refreshed feed. Each product identifier is assessed by its own rule:

| Identifier | Component |
| --- | --- |
| `brotli` | Native Google Brotli, fixed independently by branch |
| `node`, `bun` | Node.js and Bun runtimes |
| `python-brotli`, `brotlicffi` | PyPI packages |
| `brotli4j` | Java Brotli4j (Maven) |
| `envoy`, `istio` | Envoy proxy and Istio mesh |
| `debian-brotli` | Exact Debian `brotli` source-package snapshots |

Affected and fixed versions for each identifier are listed in the [methodology](docs/HTTP2SHELL.md). The [verified source matrix](docs/SOURCES.md) records the primary sources behind the rules.

## Limits

- Native Brotli maintenance fixes are independent from runtime and package fixes.
- Python versions below the shared advisory lower bound are disputed and remain unknown.
- Envoy findings use the exact affected patches named by its maintainer; older patches stay unknown.
- Debian assessment requires exact source package, release, and version provenance. It does not infer patch state for binary packages or Node.js from libbrotli alone.
- Red Hat generic comparisons are disabled.
- Vendor, custom, or backported builds need vendor review. A reported fixed version is not a verified deployed patch, and a declared dependency does not prove an installed or loaded copy.
- Configuration, reachability, and mitigation are operator-supplied evidence and never override version status.

The checker does not provide exhaustive discovery, SBOM ingestion, loaded-code attestation, passive website scanning, or reachability tests. It complements [node2shell-check](https://github.com/CompleteTech-Security/node2shell-check), whose Node.js interface and ownership remain unchanged. See [scope and template parity](docs/SCOPE.md).

### Safety and privacy

- The checker reads only the local inputs and optional logo you supply and writes only the output you choose. It performs no network calls, shell execution, application imports, or decoder invocations.
- Input parsing is bounded, HTML output escapes input values, and CSV cells that look like formulas are neutralized.
- Output is staged and published atomically, never silently overwritten, and cannot replace an input, the checker, or a logo.
- `collect_python.py` reads installed package metadata only, in the interpreter that runs it. It never imports Brotli or application code. Run it only in an environment you are authorized to inspect.
- Use only authorized inventories, and keep real inventories, reports, and secrets outside Git. Repository examples are synthetic.

## Reference

Supply at least one input. `--component`, `--inventory`, `--pip-list`, and `--node-inventory` are repeatable and combinable; each creates independent observations.

| Input | Source |
| --- | --- |
| `--component PRODUCT=VERSION` | A version supplied on the command line. |
| `--inventory PATH` | Canonical multi-component JSON inventory. |
| `--pip-list PATH` | Output of `python -m pip list --format=json`; only Brotli and brotlicffi entries are assessed. |
| `--node-inventory PATH` | An existing node2shell-check collector v1 file. |

| Option | Default | Behavior |
| --- | --- | --- |
| `--format csv\|json\|html` | `csv` | Output format; all formats carry the same findings and report metadata. |
| `--output PATH` | stdout | Atomically publish a completed report. |
| `--force` | off | Replace an existing output file. Inputs, the checker, and logo files stay protected. |
| `--brand NAME` | CompleteTech LLC | HTML organization label. |
| `--logo PATH` | Bundled `assets/logo.png` for the default brand, if present | Embed a PNG up to 1 MiB. A custom brand omits the default logo. |
| `--fail-on-finding` | off | Exit 1 for `potentially_affected` or `unsupported_runtime` results. |
| `--version`, `--help` | | Print the tool version or usage. |

The [CLI and schema reference](docs/REFERENCE.md) documents the canonical inventory, adapters, field limits, all options, exit codes, and result schema. Unknown identifiers produce unknown coverage, not a guessed match.

| Exit code | Meaning |
| --- | --- |
| `0` | The report was written without operational errors. |
| `1` | With `--fail-on-finding`, at least one result is `potentially_affected` or `unsupported_runtime`. |
| `2` | Operational failure: invalid arguments, or an input, collection, or output error. Valid observations from other inputs are kept where possible. |
| `130` | Interrupted. |

An interruption during assessment publishes completed component observations with `complete=false`. An interruption during output preserves an existing destination and may leave no new report. Operational errors are not assessment results, and a partial report is not complete.

### Collect Python package metadata

`collect_python.py` reads distribution metadata for Brotli and brotlicffi in the current interpreter and writes a canonical JSON inventory to stdout. It does not import either package. It exits with code 2 if it finds more than 10000 Brotli or brotlicffi distributions, or a version longer than 128 characters. Its output does not attest loaded code or other environments.

## Notes

### Documentation

- [CLI and schemas](docs/REFERENCE.md): canonical multi-component JSON, pip-list subset, Node collector adapter, all options, exit codes, and result schema.
- [Brotli methodology](docs/HTTP2SHELL.md): affected and fixed intervals, uncertainty, decoder prerequisites, mitigation, and remediation.
- [Verified sources](docs/SOURCES.md): primary-source matrix, exact Debian snapshot, and unresolved disagreements.
- [Scope and template parity](docs/SCOPE.md): what this repository covers and what it deliberately excludes.
- [Validation](docs/VALIDATION.md): test coverage, example reproduction, and visual checks.
- [Changelog](CHANGELOG.md).

### Agent skill

The [agent skill](skills/http2shell-check/SKILL.md) invokes this CLI using authorized local inventories, including after separate installation. To install it separately, copy the entire `skills/http2shell-check/` directory to `.agents/skills/http2shell-check/` in your chosen project, or to your agent's personal skill directory. Preserve any existing installation before copying. The installed skill locates the checker separately; it does not bundle another implementation.

### Development and contribution

```sh
python -m unittest -v
python http2shell_check.py --help
git diff --check
```

Tests use synthetic inputs and mocks only. See [validation](docs/VALIDATION.md) for test coverage and how the synthetic example report is regenerated. Open a focused issue and pull request; see [CONTRIBUTING.md](CONTRIBUTING.md). Report sensitive checker flaws privately as described in [SECURITY.md](SECURITY.md).

## Licensing

Licensed under [AGPL-3.0](LICENSE), including commercial use under its terms, or under a separately agreed [commercial license](LICENSING.md) from CompleteTech LLC. Names and logos have [separate brand restrictions](BRAND_ASSETS.md). See the [changelog](CHANGELOG.md) for project changes.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
