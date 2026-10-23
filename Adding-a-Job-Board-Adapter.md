Checked against v0.6.5 (commit cffcb2d) on October 23, 2026.

# Adding a job board adapter

A new ATS or job board is a code adapter, not a configuration entry: one module, one fixture, one test and a few registry lines. This page follows `docs/SOURCES.md` ("Adding an adapter") and the adapters in `kestrel/ingest/adapters/`: the company-board kinds `greenhouse`, `lever`, `ashby`, `workday`, `smartrecruiters`, `rippling`, `adp`, `paylocity` and `workable`, plus `jobspy` and the discovery-only `remoterocketship`. The `jobspy` adapter asks Indeed and Glassdoor by default (`DEFAULT_SITES` in `kestrel/ingest/adapters/jobspy.py`); Google Jobs returns nothing through the library and LinkedIn is refused. Related pages: [CLI reference](CLI-Reference), [REST API](REST-API), [MCP server](MCP-Server).

Two of Kestrel's hard rules (`CLAUDE.md`) shape every adapter.

- Kestrel never acts for you. An adapter reads a public listing and returns data. It does not apply, message, log in or fill a form. If your platform only works by submitting something, it is out of scope.
- Public data only, politely. No login-gated pages, a descriptive User-Agent (the shared client sends one), and a rate limit per host. The rule that the model never invents has an echo at this level: an adapter leaves unknown fields as `None` and never guesses.

Consulting trigger sources (SEC filings, feeds, procurement) use a parallel `SignalSource` protocol in `kestrel/ingest/signal_base.py` and are not covered here.

## The contract

The contract is in `kestrel/ingest/base.py`:

```python
@runtime_checkable
class SourceAdapter(Protocol):
    kind: str
    def validate_config(self, config: dict) -> None: ...
    async def fetch(self, config: dict, client: Any) -> list[RawPosting]: ...
```

| Piece | Rule |
|---|---|
| `kind` | The string stored in `source.kind`. Lowercase, no spaces. |
| `validate_config(config)` | Pure and structural. Check required keys and legal combinations, raise `SourceConfigError` (a `ValueError`), and never touch the network or database. The Sources page calls it before saving a source, and the runner calls it again before every scan. |
| `fetch(config, client)` | Does the I/O through the shared `client` and returns `RawPosting` objects. Raise `AdapterError` for a failure you expect, such as a bad slug, an HTTP error or a changed payload shape. |
| Database | An adapter never writes to it. `kestrel/ingest/normalize.py` owns canonicalization, dedup and persistence. |

`RawPosting` is a dataclass. Every field is optional (`raw` defaults to an empty dict), and the docstring says to fill what the payload provides and leave the rest unknown:

| Field | Notes |
|---|---|
| `external_id` | The platform's stable id. Re-sightings of a posting within one source match on this, and on `url` when the id is missing (`normalize.py`, `_find_same_posting`). |
| `url`, `apply_url` | The posting page and the apply link. |
| `title`, `org_name`, `org_url` | The platform may not give a company name. Lever and Ashby fall back to the config slug. |
| `location_raw` | The location string exactly as the platform gives it. Geography rules match names later. |
| `description_html` or `description_md` | Supply one. Normalization prefers Markdown, otherwise it unescapes and converts the HTML. |
| `employment_type`, `is_remote`, `remote_hint` | `is_remote` is `True` only when the platform says so unambiguously. |
| `comp_min`, `comp_max`, `comp_currency`, `comp_interval` | `comp_interval` is `year`, `month`, `day` or `hour`. Absence means unknown, never zero. |
| `date_posted` | An ISO date or datetime string. |
| `size_band`, `sector`, `ownership` | Organization hints, only when the payload states them. |
| `raw` | The original payload for this posting. |

There is no `source_kind`, `source_id` or `posted_at` field. The runner already knows which source it is running.

## What the runner does with your adapter

`kestrel/ingest/runner.py`, `run_source`, works like this:

1. Looks up the adapter by `source.kind` with `get_adapter`. No adapter means an `AdapterError`.
2. Calls `adapter.validate_config(source.config)`, then `await adapter.fetch(source.config, http)`.
3. On `SourceConfigError` or `AdapterError` it records the message and increments the source's failure counter. Any other exception is logged as `scrape_unexpected_error` and counted the same way, so an uncaught `httpx.HTTPStatusError` still produces a `partial` run and not a crash. Raising `AdapterError` gives you a readable message instead.
4. Normalizes and stores each posting separately. One bad posting increments an error count and does not fail the source.
5. Marks the run `ok` or `partial`. Three consecutive failures disable the source and create a notification. Any success, including an empty one, resets the counter.
6. For a `jobspy` source only, it records postings per job board in `counts["by_site"]` (from the `site` tag JobSpy puts in `raw`), so the Sources page can say when a board found nothing. It then calls `discover_boards` (below). A failure there is logged and never changes how the run went.

### Company boards found from job links

You cannot search Greenhouse, Lever, Ashby, Workday, SmartRecruiters, Rippling, ADP Workforce Now, Paylocity or Workable across companies, so Kestrel finds boards from the links in JobSpy results. `kestrel/ingest/board_discovery.py` reads each posting's `apply_url` and `url`, matches the host exactly (`board_from_url`), and adds a `Source` for each board it does not already have, with `origin="discovered"`, a 24 hour cadence, and the enabled state of the search that found it. A `grnh.se` short link is followed one hop, at most 20 per run. At most 40 found boards exist per track. A board already present in any state is never added again, so a company you turned off stays off. Found boards are read directly from then on, and dedup ranks that copy first.

The same function also receives the employer links of a discovery-only source. `remoterocketship` sets `discovery_only = True`, returns only each posting's employer `url`, and `run_source` passes those links to `kestrel/ingest/employer_links.py` instead of storing them. A recognized board link becomes a found board. Any other link is read once from the employer's public page for schema.org `JobPosting` data, with robots.txt checked.

Roles from a found board go through a smart filter (`kestrel/ingest/smart_filter.py`). A role is kept when its level is unknown or at or above your floor and its field words overlap your target titles or at least two of your pursuits. The rest are stored and sent through Tier 0 as usual, but their first scoring task waits in a background lane. See [Task queue and concurrency](Task-Queue-and-Concurrency). Nothing is rejected.

If your new adapter is for a platform with a public board URL, add its host pattern to `board_from_url` and its entry to `PLATFORMS` so a link can lead to it. Otherwise it is added by hand only.

A scan never crosses the line into acting for you. It reads, stores and enqueues embedding work.

## The shared HTTP client

`fetch` receives an `HttpClient` from `kestrel/ingest/http.py`. Use it for every request so rate limits are shared across the run.

| Method | Use |
|---|---|
| `await client.get_json(url, **kw)` | GET, return parsed JSON. |
| `await client.post_json(url, json=body, **kw)` | POST a JSON body, return parsed JSON. Workday uses it. |
| `await client.get_text(url, **kw)` | GET, return text. |

The keyword arguments are `rate_per_sec`, `headers`, `check_robots` and `retries` (and `follow_redirects` on the lower-level `request`). A non-2xx response raises `httpx.HTTPStatusError`; the message has the query string removed so an API key cannot leak into logs. The client retries transport errors and 429, 403 and 503 responses with a short backoff, up to three attempts by default.

`check_robots` defaults to `False`. The ATS adapters call documented public JSON endpoints and do not set it. An adapter that reads ordinary web pages should pass `check_robots=True`, as `kestrel/ingest/signal_sources/pe_portfolio.py` does. The `ingest.respect_robots` setting then decides whether the check is enforced.

Never call `requests` or any other synchronous HTTP library from an adapter. If a library you need is synchronous, wrap it in `asyncio.to_thread()`, as the `jobspy` adapter does (`CLAUDE.md`, code conventions).

## A minimal adapter

This skeleton is modeled on `kestrel/ingest/adapters/lever.py`. The "Acme ATS" API is made up; take real URLs and field names from a real response. Save it as `kestrel/ingest/adapters/acmeats.py`.

```python
"""Acme ATS adapter (illustrative).

GET https://careers.example.com/api/v1/boards/{board}/jobs -> {"jobs": [...]}.

GOTCHAS this adapter handles:
  - The job title is `position`, not `title`.
  - `location` is an object, `{"city": ..., "country": ...}`, not a string.
  - `posted_at` is epoch seconds and can be null.
  - An unknown board returns 404, which becomes a partial run through AdapterError.
"""

from __future__ import annotations

from datetime import UTC, datetime
from typing import Any

import httpx

from kestrel.ingest.base import AdapterError, RawPosting, SourceConfigError

_BASE = "https://careers.example.com/api/v1/boards"


class AcmeAtsAdapter:
    kind = "acmeats"

    def validate_config(self, config: dict) -> None:
        # Structural checks only: no network, no database.
        if not config.get("board"):
            raise SourceConfigError("acmeats source requires a 'board' (the board slug)")

    async def fetch(self, config: dict, client: Any) -> list[RawPosting]:
        self.validate_config(config)
        board = config["board"]
        try:
            data = await client.get_json(f"{_BASE}/{board}/jobs")
        except httpx.HTTPStatusError as exc:
            if exc.response.status_code == 404:
                raise AdapterError(f"Acme ATS board not found: {board}") from exc
            raise AdapterError(f"Acme ATS fetch failed for {board}: {exc}") from exc
        jobs = data.get("jobs", []) if isinstance(data, dict) else []
        return [self._to_posting(j, board) for j in jobs if isinstance(j, dict)]

    def _to_posting(self, job: dict, board: str) -> RawPosting:
        loc = job.get("location")
        location_raw = None
        if isinstance(loc, dict):
            parts = [loc.get("city"), loc.get("country")]
            location_raw = ", ".join(p for p in parts if p) or None
        return RawPosting(
            external_id=_str(job.get("id")),
            url=_str(job.get("url")),
            title=_str(job.get("position")),  # NOT `title`
            org_name=board,  # this API has no company name, so the slug stands in
            location_raw=location_raw,
            description_md=_str(job.get("description_text")),
            date_posted=_epoch_to_iso(job.get("posted_at")),
            raw=job,  # keep the whole payload; nothing is guessed
        )


def _epoch_to_iso(value: Any) -> str | None:
    if isinstance(value, bool) or not isinstance(value, (int, float)):
        return None
    return datetime.fromtimestamp(value, tz=UTC).isoformat()


def _str(value: Any) -> str | None:
    return str(value) if value not in (None, "") else None
```

Points that follow the existing adapters:

- The class has a `kind` attribute and no base class. `SourceAdapter` is a runtime-checkable `Protocol`.
- Helpers like `_str` and `_epoch_to_iso` return `None` for missing or wrongly typed values. No salary, date or remote flag is invented.
- `fetch` calls `validate_config` itself, as Lever, Ashby and Greenhouse do.
- A payload quirk goes in the module docstring and in a code comment, with a test that pins it.

## Register it

Registering is more than the adapter file. Each line below is needed or is guarded by a test.

| # | File | Change |
|---|---|---|
| 1 | `kestrel/ingest/adapters/acmeats.py` | The adapter above. |
| 2 | `kestrel/ingest/adapters/__init__.py` | Import the class and add an instance to the tuple that is registered at the bottom of the file. `register()` stores it by `adapter.kind`. |
| 3 | `kestrel/db/enums.py` | Add `"acmeats"` to the `SOURCE_KINDS` tuple. Kinds are plain text in the database, so no migration is needed. Without this the Sources page cannot offer the kind. |
| 4 | `kestrel/ingest/dedup.py` | Add the kind to `_PRIORITY`. Lower rank is more canonical, and the ATS platforms tie at 0. An unmapped kind ranks 9, the least canonical. |
| 5 | `kestrel/ingest/catalog.py` | Add an entry to `_DESCRIPTIONS` (shown below). `tests/test_about_sources.py` fails until you do, by design. |
| 6 | `tests/fixtures/acmeats.json` and `tests/test_acmeats_adapter.py` | The fixture and test, below. |
| 7 | `docs/SOURCES.md` and `SPEC.md` Appendix A | Add the kind to the table and record the verified payload shape. |

The catalog entry follows the existing ones. The keys are read by `SourceKindInfo`:

```python
"acmeats": {
    "name": "Acme ATS",
    "category": CATEGORY_ATS,
    "track": "employment",
    "fetches": (
        "The public job list for one board: "
        "careers.example.com/api/v1/boards/{board}/jobs. One request per scan."
    ),
    "provide": "The board slug from the careers URL.",
    "config_example": {"board": "examplecompany"},
    "rate_limit": "Shared default, 2 requests/second per host; one request per scan.",
    "region": _WORLDWIDE,
},
```

`config_example` must pass your own `validate_config`. `tests/test_about_sources.py` runs each example through the Sources page validator, `_validate_source_config` in `kestrel/web/pages/sources.py`. `CATEGORY_*` and `_WORLDWIDE` are defined near the top of `catalog.py`.

Optional and situational places, depending on what your platform is:

| File | When |
|---|---|
| `kestrel/resources/config/filters.yml` | The `direct_ats` soft signal in the employment Tier 0 rules lists the five ATS kinds in `source_kind_in(...)`. Add yours if it posts directly from the employer. |
| `kestrel/analytics/run_summary.py` | `_KIND_WORDS` maps a kind to its display name. Without an entry the name is derived from the kind. |
| `kestrel/doctor.py` | `_ATS_KINDS` lists the kinds the doctor probes when a source of that kind is enabled. |
| `kestrel/ingest/board_lookup.py` | Supports the "Watch a company's job board" lookup for four kinds. Only extend it if you can probe a board by company name. |
| `kestrel/ingest/catalog.py` | `_EASY_ADD` and the `preferred` list in `_ordered_kinds` control the Help page wording and order. |

`docs/SOURCES.md` also lists an example row in `kestrel/resources/config/sources.yml` as a step. At this commit that file ships only the SAM.gov row, because searches and boards are created on the Sources page, so there is no example row to add.

## Fixture and test

Tests never call a live endpoint (`CLAUDE.md`, build discipline). Capture one real payload, replace identifying data, and save it as `tests/fixtures/<kind>.json`. A platform that needs a list call and a detail call gets two files, as with `smartrecruiters_list.json` and `smartrecruiters_detail.json`. Include at least one posting with missing optional fields so the `None` paths are exercised, like the null salary in `tests/fixtures/lever.json`.

```json
{
  "jobs": [
    {
      "id": 1001,
      "position": "Head of Infrastructure",
      "url": "https://careers.example.com/acme/jobs/1001",
      "location": {"city": "Austin", "country": "US"},
      "description_text": "Lead the infrastructure team.",
      "posted_at": 1753000000
    },
    {
      "id": 1002,
      "position": "IT Operations Manager",
      "url": "https://careers.example.com/acme/jobs/1002",
      "location": null,
      "description_text": "Run day-to-day IT operations.",
      "posted_at": null
    }
  ]
}
```

The test is modeled on `tests/test_lever_adapter.py`. It uses `respx` to stand in for the network, a real `HttpClient` so rate limiting and error mapping run, and `respect_robots=False` so the test does not fetch `robots.txt`.

```python
"""Acme ATS adapter maps the payload correctly, with respx standing in for the network."""

from __future__ import annotations

import json
from datetime import UTC, datetime
from pathlib import Path

import pytest
import respx
from httpx import Response

from kestrel.config import get_settings
from kestrel.ingest.adapters.acmeats import AcmeAtsAdapter
from kestrel.ingest.base import AdapterError, SourceConfigError
from kestrel.ingest.http import HttpClient

_FIXTURE = json.loads((Path(__file__).parent / "fixtures" / "acmeats.json").read_text())
_URL = "https://careers.example.com/api/v1/boards/acme/jobs"


async def _fetch(board: str = "acme"):
    s = get_settings().ingest
    async with HttpClient(user_agent=s.user_agent, respect_robots=False) as client:
        return await AcmeAtsAdapter().fetch({"board": board}, client)


@respx.mock
async def test_field_mapping():
    respx.get(_URL).mock(return_value=Response(200, json=_FIXTURE))
    postings = await _fetch()

    assert len(postings) == 2
    first = postings[0]
    assert first.title == "Head of Infrastructure"  # from `position`
    assert first.location_raw == "Austin, US"
    assert first.org_name == "acme"
    assert first.external_id == "1001"
    expected = datetime.fromtimestamp(1753000000, tz=UTC).isoformat()
    assert first.date_posted == expected
    assert first.comp_min is None  # absent stays None, never guessed
    assert first.raw["id"] == 1001


@respx.mock
async def test_null_location_and_date():
    respx.get(_URL).mock(return_value=Response(200, json=_FIXTURE))
    second = (await _fetch())[1]
    assert second.location_raw is None
    assert second.date_posted is None


@respx.mock
async def test_unknown_board_raises_adapter_error():
    respx.get("https://careers.example.com/api/v1/boards/nope/jobs").mock(
        return_value=Response(404)
    )
    with pytest.raises(AdapterError, match="board not found: nope"):
        await _fetch("nope")


def test_validate_config_requires_board():
    with pytest.raises(SourceConfigError):
        AcmeAtsAdapter().validate_config({})
```

Conventions the existing tests follow:

- Async tests need no marker. `pyproject.toml` sets `asyncio_mode = "auto"`.
- `tests/conftest.py` points `KESTREL_DATA_HOME` at a throwaway folder for every test, so `get_settings()` works and no real data is touched.
- Assert the field mapping, each gotcha you documented, the not-found path as `AdapterError`, and that `validate_config` refuses each missing required key.
- `respx.get(url)` without the query string still matches a request that has one. The Lever and Greenhouse tests rely on this.

Run them with:

```bash
uv sync --extra dev
uv run pytest tests/test_acmeats_adapter.py
uv run pytest tests/test_about_sources.py
uv run ruff check
```

Before pushing, run `uv run --extra dev python scripts/check.py`. CI minutes are metered, so push only when it ends with `Ready to push.` (`CLAUDE.md`).

## Try it end to end

On the Sources page, add a source under Advanced. Give it a name, the `employment` track, kind `acmeats`, a cadence in hours and a JSON config such as `{"board": "examplecompany"}`. The page runs `validate_config` before saving. Then scan that source from the terminal:

```bash
uv run kestrel scan --source "Acme ATS example"
```

The command prints `name [acmeats] -> status: counts`. A bad slug shows up as `partial` with the `AdapterError` text. See [CLI reference](CLI-Reference) for the other `scan` options.

## Platform notes

Per-platform quirks for the newer adapters. Each is recorded in the adapter's docstring.

- Rippling (`rippling`, config `slug`): the list repeats a posting once per location with the same `uuid`, so the adapter merges rows by id. The title is `name` with stray spaces, and the description and date are only in the detail request.
- ADP Workforce Now (`adp`, config `cid`, optional `cc_id` and `lang`): `$skip` is 1-based (1, 21, 41), and `$skip=0` returns a short page, so it is never sent. Pages cap at 20 whatever `$top` says. The host publishes no robots.txt (the path redirects to the sign-in page), so the adapter stays at 1 request a second. The payload names no employer, so `company_name` or the `cid` is used.
- Paylocity (`paylocity`, config `board_id`): there is no usable JSON list. The adapter reads the JSON the careers page embeds as `window.pageData`, decoding one JSON value from that point rather than cutting it out with a regex. The body comes from each posting page's ld+json. Dates come from the list's `PublishedDate`, because the posting page's `datePosted` has a wrong UTC offset.
- Workable (`workable`, config `slug`): the list is a POST to the careers API v3 (`/api/v3/accounts/{slug}/jobs`, body `{}`) and each posting's body is a GET on API v2 (`/api/v2/accounts/{slug}/jobs/{shortcode}`). Internal and unpublished results are skipped. Pagination is unverified: the captured board had `total` equal to the result count. The adapter follows a `nextPage` token if one appears and otherwise returns what it has with a logged warning. The `www.workable.com/j/` pages are disallowed by robots.txt and are never fetched.
- Paycom has no adapter. Its robots.txt disallows the job list endpoint, and the career page is a shell that calls that list. Revisit only if Paycom publishes an allowed list or a feed.
- RemoteRocketship (`remoterocketship`): the endpoint needs its trailing slash (`/api/openclaw/jobs/`; without it the server answers 308). The reply is read for each job's `url` only. The key comes from `.env` (`REMOTEROCKETSHIP_API_KEY`, or the name in `api_key_env`), never from the config.

## Payload traps already paid for

These come from the adapters' own docstrings, which record what was verified against live responses:

- Lever: the title is `text`, not `title`. `createdAt` is epoch milliseconds.
- Greenhouse: `location` is an object, and `content` is HTML-escaped HTML.
- Workday: the job list is a POST capped at 20 per page with no description. The detail is a separate GET, and `postedOn` in the list is a human string, not a date.
- SmartRecruiters: the title is `name`, the list carries no description, and identifiers are case sensitive.
- Ashby: the board token is case sensitive. Compensation is absent, not zero, unless the board shows it.
- JobSpy: synchronous, so it runs in `asyncio.to_thread()`. A source that names no boards asks Indeed and Glassdoor, never every site JobSpy knows.
