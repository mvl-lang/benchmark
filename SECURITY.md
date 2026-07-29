# Security Policy — MVL benchmark suite

**This repository contains deliberately vulnerable code. That is its purpose.**

Read this before filing a report or running anything here. It takes precedence
over the [organisation policy](https://github.com/mvl-lang/.github/blob/main/SECURITY.md),
which still governs reporting, timelines and disclosure for anything genuinely in
scope.

---

## What this repository is

A comparative benchmark. Each case pairs a **known vulnerability, implemented
faithfully in a language that permits it**, with an MVL attempt showing whether
the compiler rejects the same mistake. The vulnerable side has to be real, or the
comparison proves nothing.

It currently holds:

- **6 CVE reproductions** — Heartbleed (CVE-2014-0160), Log4Shell
  (CVE-2021-44228), Dirty Pipe (CVE-2022-0847), HTTP/2 Rapid Reset
  (CVE-2023-44487), LangChain prompt injection (CVE-2024-3402), and a Rust Binder
  race (CVE-2025-68260)
- **15 CWE / OWASP comparatives** — the OWASP Top 10 (2021) plus five CWE Top 25
  entries
- **30 `vulnerable.*` sources**: 10 Go, 7 C, 6 Python, 5 Rust, 1 TypeScript,
  1 Java

Some samples exercise command execution, SQL string concatenation, path
traversal, unsafe deserialisation and out-of-bounds access **on purpose**.

## Not vulnerabilities

Do not report these. They are the content:

- any finding in a `vulnerable.*` file
- any finding in `cve_replication/*/` or `cwe_comparative/*/`
- SAST, dependency-scanner or CodeQL output pointing at the above
- the CVEs themselves — they are public, fixed upstream, and reproduced here for
  comparison
- deliberately unsafe Rust, unchecked C, or SQL built by concatenation in a
  sample whose point is that it is unsafe

**A scanner alerting on this repository is working correctly.** If you are running
one across the organisation, exclude `cve_replication/` and `cwe_comparative/`, or
expect permanent noise.

## Do not run this against anything you care about

The samples are for local, disposable environments.

- Build products are **not distributed** — `*_demo`, `*.dSYM/`, `*.o`, `*.class`
  and `__pycache__/` are gitignored, so nothing pre-compiled ships from here. You
  compile the vulnerable code yourself, deliberately.
- `zmq_hello` and several suites open **local network sockets**.
- The Rapid Reset case generates **HTTP/2 traffic patterns designed to exhaust a
  server**. Point it at your own loopback listener and nothing else. Aiming it at
  a third party is an attack, and your problem.
- Nothing here should run on a shared host, in a production network, or in CI with
  credentials in the environment.

## What *is* in scope

A narrow set, and worth reporting:

- **A vulnerable sample that escapes its intended blast radius** — writes outside
  its own directory, reaches the network when it should be loopback-only, or
  persists state after exit. The samples are supposed to be contained; a
  containment failure is a real bug.
- **A `Makefile`, `run_tests.sh` or `test-all.sh` that executes something
  unexpected**, or that could be induced to, given a hostile file in the tree.
- **A wrong claim about MVL.** If a `matrix.md` or `analysis.md` says MVL rejects
  something at compile time and it does not, that is a false security claim, and
  it matters more than any finding in the vulnerable code. Report it privately —
  it is a defect in the compiler's guarantees, tracked under
  [`mvl-lang/mvl`'s policy](https://github.com/mvl-lang/mvl/blob/main/SECURITY.md).
- **A CVE reproduction that misrepresents the original** — wrong mechanism, wrong
  affected versions, or a fix characterised incorrectly. That is a correctness
  issue with security consequences for anyone reading it as reference material.

## Accuracy caveat, stated plainly

The CVE analyses here were written for comparison, not as authoritative advisories:

- most carry **no citation to NVD or the upstream advisory**
- CVSS scores and affected-version ranges were transcribed by hand
- several result tables are hand-maintained and have drifted from the files they
  describe

**Do not use this repository as a reference for CVE details.** Go to
[nvd.nist.gov](https://nvd.nist.gov) or the vendor advisory. Improving the
provenance here is welcome as a normal pull request — no need for the private
channel.

## Reporting

For anything in the in-scope list above: email `abuse@schubergphilis.com` with
`[benchmark]` in the subject, or use GitHub private vulnerability reporting.

For everything else — a wrong table, a missing citation, a sample that no longer
compiles — open a normal issue or pull request. That is not a security matter and
handling it publicly is faster for everyone.
