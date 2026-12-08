<!--
SPDX-FileCopyrightText: 2026 Peter Lemenkov <lemenkov@gmail.com>
SPDX-License-Identifier: MIT
-->

# Notes for coding agents

This file collects repeatable procedures for automated / AI agents working
on `sqlalchemy-seerdb`. It mirrors the driver's own
[`AGENTS.md`](https://github.com/seerdb/seerdb/blob/master/AGENTS.md); the
driver's [`CONTRIBUTING.md`](https://github.com/seerdb/seerdb/blob/master/CONTRIBUTING.md)
states the project's clean-room posture, which applies here too even though
this package never touches the wire: it consumes seerdb's DB-API surface and
nothing below it.

## What this package is

A SQLAlchemy dialect, `oracle+seerdb://`, on top of the seerdb driver. Its
measure is SQLAlchemy's own dialect compliance suite (`test/test_suite.py`
imports it whole), run against live Oracle servers. The suite is a progress
report, not a gate: a run is read by its numbers and by *why* something fails,
never by green alone.

## Cutting a release

Releases publish to PyPI automatically via GitHub Actions Trusted Publishing,
triggered when the maintainer **pushes a version tag**. An agent's job is to
*prepare* the release on a branch and open the PR — never to merge or tag it.
The flow is the driver's, so the two repositories share one procedure:

1. **Branch off `master`**, named `release-x.y.z` (e.g. `release-0.2.0`).

2. **Bump the version in both places — they must stay in sync:**
   - `pyproject.toml` → `version = "x.y.z"`
   - `sqlalchemy_seerdb/__init__.py` → `__version__ = 'x.y.z'`

   `test/test_version.py` fails when they drift, and the packaging job runs
   it.

3. **Set the driver floor honestly.** If this release depends on driver fixes,
   raise `seerdb>=…` in `pyproject.toml`'s `dependencies` to the first seerdb
   release that carries them, and say which fixes in the commit message. A
   dialect release must never require an unreleased driver.

4. **Open a PR** against `master` titled `Release x.y.z`. In the body, state
   the validation status: which tiers the compliance suite passed on, against
   which released driver (the pinned driver the push run tests, or a run of
   the released-driver workflow pinned to that version), and any known
   failures with their tickets.

5. **Stop there. Do NOT merge the PR, and do NOT create or push the tag.** The
   maintainer reviews, merges, tags `x.y.z`, and the tag publishes through
   `release.yml`: a GitHub Release, then PyPI via Trusted Publishing from the
   `pypi` environment. PyPI has to know that publisher (owner `seerdb`,
   repository `sqlalchemy-seerdb`, workflow `release.yml`, environment
   `pypi`), registered once on the project's PyPI page, as a pending
   publisher before the first release.

### Versioning

Semantic versioning against the dialect's public surface: the URL scheme, the
connect arguments it derives, the SQLAlchemy types it maps, and its
`requirements.py` (what it claims the backend can do). A tighter driver floor
alone is a **patch**; a new capability the suite now exercises is a **minor**;
a change to what an existing URL or type does is a **major**.

## Running the compliance suite

```
pytest --dburi "oracle+seerdb://user:password@host:1521/?service_name=XE"
```

- `test.cfg` is mandatory and must stay: SQLAlchemy's pytest plugin reads it
  with `configparser`, not from `pyproject.toml`. Without it the whole module
  fails to collect.
- The suite needs a second schema named `test_schema` and a test user that can
  reach into it: `test/prepare_test_schema.py`, run as a DBA, does all of it
  (the README's "one setup step"), and CI runs the same script. Three
  environment traps found the hard way, each of which looks like a driver bug
  until it is not, are what the script does beyond creating the user:
  - the test user's tables must live in the `USERS` tablespace, because the
    Oracle dialect hides `SYSTEM`-tablespace tables from reflection and the
    suite then never empties them between tests (rows "survive", ORA-00001);
  - the test user needs `SELECT ANY SEQUENCE`, or sequences in `test_schema`
    are invisible to reflection and get re-created (ORA-00955);
  - the recycle bin refills with every run and one test insists the default
    schema owns no sequences: purge it, or turn it off on a testbed.
- Run classes with `-k`, never whole-suite `-k` expressions with `%` in them
  (pytest mangles them), and add `-p no:randomly` when comparing two runs.
- `SEERDB_SPY=1` with `-s` prints one stderr line per execute, commit and
  rollback the driver receives, with the connection identity and rowcount
  (`test/conftest.py`). Use it when a failure will not reproduce locally: the
  suite swallows some of its own errors (the per-test DELETE among them) and
  prints them from a passing test's teardown, which pytest never shows.

### `requirements.py`

`sqlalchemy_seerdb/requirements.py` tells the suite what the backend can do.
Open a requirement only after verifying it live on the tier it claims; close
one with the reason in a comment. Gate on the server version through
`config.db.dialect.server_version_info` when a capability starts at a release
(identity columns and therefore `autoincrement_insert` start at 12c), so the
tests below it skip with the reason instead of failing. Never deselect tests
to make a run green.

## Compatibility contract

The driver and this dialect release independently, so each one's suite says
what the other may rely on:

- **This dialect must pass against the released driver**, whatever its
  dependency floor resolves to. The on-demand/weekly `released.yml` and
  `releases.yml` run the suite against the floating `latest` and `tag`, and
  against the exact release pairing a user installs; a release PR records
  their result (see "Cutting a release"). A failure there is either a driver
  regression, to be raised on the driver's side, or a dialect change that has
  to wait for the next driver release.
- **The push/PR suite pins one released driver and pinned server images**, so
  it measures the dialect alone: a driver release or an Oracle image roll
  cannot turn it red on a change that touched neither — which is exactly how a
  server-image roll (23ai `23-slim`, 23.26.3 → 23.26.4) once reddened an
  unrelated PR. Adopting a newer driver or server is a deliberate bump of
  those pins, not a surprise.
- **The driver, for its part, must pass this dialect's newest release** (its
  `SQLAlchemy` workflow checks out this repository's newest tag). A driver
  change that breaks the released dialect fails there, on the driver's side;
  this is what pairs the two masters now that no leg here runs the driver's.

Release order follows: the driver releases first, then this dialect raises
its `seerdb>=` floor, bumps the push/PR driver pin to match, and releases.

## CI

Three workflows, one job definition:

- `compliance.yml` is reusable and takes `seerdb`: `latest` (the release a
  user installs, whatever the dependency floor resolves to on PyPI), `tag`
  (the driver's newest git tag, the same release without PyPI's index lag),
  `master` (the driver's git master) or a pinned release such as `3.6.0`. The
  Oracle server images are pinned to exact patch releases in its matrix, not
  floating major tags, so the server never rolls forward under a run.
- `tests.yml` pins it to one released driver — the latest stable — on every
  push and pull request. It tests the dialect against a fixed driver and a
  fixed server, so only a change in this repository can move its result. Bump
  the pin (the `seerdb:` matrix value) deliberately when adopting a newer
  driver.
- `released.yml`, "SQLAlchemy vs released seerdb", runs it on demand from the
  Actions tab (version box, default `latest`) and weekly: this is where drift
  against the floating released driver surfaces, out of the per-PR path.
- `releases.yml`, "Releases (tags, and PyPI)", pairs release with release two
  ways, on demand and weekly: this repository's newest git tag against the
  driver's newest git tag, and this repository's newest PyPI release against
  the driver its floor resolves to on PyPI, the exact pairing a user installs.
  `compliance.yml`'s `dialect` input (`checkout` | `tag` | `pypi`) selects the
  dialect side; the wheel ships only the package, so `pypi` takes the harness
  (`test/`, `conftest.py`, `test.cfg`) from the checkout at the matching tag.

Right after a driver release, a `latest` leg can fail with "no matching
distribution" while PyPI's index propagates; rerun it before reading anything
into it.
