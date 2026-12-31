# 0011. Ship the demo API on an image with no known vulnerabilities

- **Status**: Accepted
- **Date**: 2026-09-26

## Context

The first image scan in CI reported 159 findings. Read properly, none was critical, and almost none
could be fixed from this repository:

| Origin | Findings | High | Fixable |
|---|---|---|---|
| Debian 13 system packages, mostly util-linux, expat, ncurses | 154 | 44 | 0 |
| Libraries vendored inside pip (msgpack, setuptools) | 3 | 2 | 2 |

The fixable ones came from pip, which only the build stage needs. The rest waited on Debian. The
question was therefore not how to patch them, but which base image to start from.

## Options considered

Measured on the same application, with the same scanner, all severities:

| Runtime image | Total | Critical | High | Size | Shell |
|---|---|---|---|---|---|
| `python:3.13-slim` | 159 | 0 | 46 | 158 MB | yes |
| `gcr.io/distroless/python3-debian13` | 135 | 0 | 22 | 100 MB | no |
| `cgr.dev/chainguard/python` | **0** | 0 | 0 | 115 MB | no |

Distroless removes the shell and most system packages, but still ships Debian's Python 3.13.5 and
libraries, so it inherits their unfixed CVEs. Chainguard images are rebuilt daily from upstream
sources, so fixes land without waiting for a distribution release.

A third approach exists for when no clean image is available: triage each finding and record why
it does not apply, in a VEX document or a justified `.trivyignore`. On distroless the case was
solid (the util-linux CVEs are in `mount` and `nsenter`, absent from an image that only carries
`libuuid`; the tarfile, HTML and XML parser CVEs need input this API never accepts), but it is
manual work, redone for every new CVE. Removing the findings beats justifying them.

## Decision

Chainguard for both stages: `latest-dev` to install the dependencies, `latest` to run them.

Both are pinned by digest to the same day's build. The free tier only publishes `latest`, so the
tag alone would move the Python version underneath the build; the digest turns every move into a
Dependabot pull request, and keeps the build and runtime interpreters on the same version, which
compiled dependencies (pydantic-core, uvloop) require.

Two guards make the moving base safe:

- Dependencies are installed with `pip --target` into a flat directory, so no `python3.X` path is
  written anywhere a version bump could silently break.
- CI **starts the image** under the Deployment's constraints (UID 10001, read-only root filesystem,
  no capabilities) and checks that it answers. A clean scan proves an image has no known
  vulnerability, not that it works. Tested against a deliberately broken image: the check fails
  and prints the reason.

## Consequences

- Zero known vulnerabilities today, and a base that tends back towards zero on its own.
- Python 3.14 rather than 3.13, and CI tests on the same version as the runtime.
- **No shell in the container.** Debugging uses `make demo-debug`, which attaches an ephemeral
  container with its own tools. Tools are brought when needed, not shipped to every pod.
- A dependency on a vendor's free tier, whose terms changed once already. The exit is distroless,
  measured above and verified under the same constraints: a two-line change in the Dockerfile.
- "Zero" describes a date, not a property. New CVEs will be published; what changes is how fast
  the base image absorbs them.

## Update, 2026-09-26: the digests will not stay fresh on their own

This decision assumed Dependabot would raise a pull request each time Chainguard published a new
digest. That assumption does not hold reliably for this registry's `latest` tags: in at least one
public repository using `cgr.dev/chainguard/python:latest@sha256`, Dependabot declared the image
"no longer updatable" and stopped proposing bumps without warning, leaving two CVE fixes to be
applied by hand ([zachmce/nfl-pickem#189](https://github.com/zachmce/nfl-pickem/issues/189)).
One of them, CVE-2026-15308, was among the findings this image was chosen to eliminate.

The failure mode matters more than the cause: an image pinned by digest does not get worse, it
simply stops getting better, and nothing turns red. "Zero known vulnerabilities" would decay into
the same list distroless started with, silently.

Dependabot stays configured. Both stages use the same image, one dependency to Dependabot, so a
bump moves them together in a single pull request, as #17 did. It is no longer the only
safeguard: the `image freshness` workflow runs every Monday and does two things.

- It reads the build date of each pinned base image from the registry, and fails past 14 days.
  Comparing the pinned digest with the published one would not work: Chainguard rebuilds daily,
  so the two differ almost every day. Two weeks is the weekly bump plus a week of slack; past
  that, Dependabot has missed one.
- It rescans the newest image published for `main` against the day's vulnerability database, and
  fails on a fixable high or critical finding. That catches what the build could not see:
  vulnerabilities published after it.

A failed scheduled run sends a notification, so staleness and newly published CVEs both surface
without anyone having to look.

## Update, 2026-11-09: Python 3.15, and what actually stopped the bumps

Chainguard's free tier moved `latest` and `latest-dev` to Python 3.15 and publishes no `3.14`
tag. Staying on 3.14 would mean keeping a base that no longer receives fixes, so the image follows
the tag, as decided above, and CI tests on 3.15 like the runtime. The move was checked like any
other: the test suite passes on 3.15.2, the image starts under the Deployment's constraints, and
the scan reports no finding at any severity.

The digests had not moved since the build of 2026-10-02, and the `image freshness` workflow failed
every Monday from 2026-10-19, as intended. The cause was not the one described in the previous
update. Dependabot did propose a bump, #35, on 2026-10-10, and it was not merged that week.
Dependabot records a digest bump under its tag, which is always `latest-dev`, and proposes nothing
for a version it already has an open pull request for: every weekly run since reported that #35
already existed. Meanwhile #35's own digests aged past the 14-day limit and gathered four fixable
critical findings. Dependabot did not react to `@dependabot recreate` on #35, most likely because
it was by then 30 days old, so the current digests were set by hand on its branch, and it was
merged.

Two rules follow. A digest pull request is merged within the week. One that has aged is refreshed
with `@dependabot recreate` while it is under 30 days old, or by hand on its branch after that,
then merged. It is never closed: Dependabot does not propose again a version whose pull request was
closed, and here that version, `latest-dev`, never changes, so a closed one would most likely hold
back every later bump. And the freshness check stays: it is what made this visible.

## Update, 2026-12-31: Digestabot raises the bumps

Merging #35 unblocked nothing. Every weekly run of Dependabot from 2026-11-14 to 2026-12-26 ended on
the same line: "Pull request #35 already exists for chainguard/python with latest version
latest-dev". Why it still counts a merged pull request is not known; that its branch had been
changed by hand is a guess. The digests reached 53 days, the freshness check failed every week from
2026-11-23, and the published image gathered 82 findings, ten of them high. They were set by hand
once more (#84).

The two rules above asked people to work around a tool that knows a digest bump by its tag, when the
tag never changes. [Digestabot](https://github.com/chainguard-dev/digestabot), which Chainguard wrote
for this way of pinning, compares the digests themselves. The `base image bump` workflow runs it
every Monday, ahead of the freshness check:

- Both stages move in one pull request. While it stays open, the next run refreshes it, so it cannot
  age; if it was closed, the next run opens another. Neither rule is needed any more.
- A new digest is proposed only if Chainguard's release workflow signed it. Otherwise the job fails.
- It uses the workflow's own token, so no secret is stored. In exchange, GitHub waits for a click on
  "Approve workflows to run" before it runs the checks of that pull request, and the repository must
  allow Actions to open pull requests.

Renovate would do it too, and could replace Dependabot altogether. It was not chosen because it is an
app with write access to the repository, where one image needed a fix.

Dependabot keeps everything else, and no longer lists the Dockerfile. The freshness check stays, for
the reason given in November: it is what made this visible, a second time.
