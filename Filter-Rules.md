Checked against v0.6.1 (commit 3b06892) on October 19, 2026.

# Filter rules

This page covers Tier 0, the rule layer that runs before any model sees a posting. It explains `filters.yml`, the helper whitelist, how to add a helper, and why generator expressions are banned. For where Tier 0 sits in the pipeline, see [Architecture overview](Architecture-Overview).

Tier 0 is pure Python. It costs no model time. Each rule is a short expression, and the whitelisted helpers in `kestrel/rules/helpers.py` do the actual work.

## How a sweep works

`run_tier0_batch()` in `kestrel/pipeline/tier0.py` walks every opportunity at stage `new` that is not archived. For each one, `evaluate_tier0()` does this:

1. Hard blockers run in file order. The first one whose `when:` is true rejects the role. The stage becomes `t0_reject` and `stage_reason` is stored as `blocker:<rule id>: <reason>`.
2. If no blocker fires, every soft signal that is true adds its `weight` to a `pre_score`. The stage becomes `t0_pass`, and one `t1` task is enqueued with priority `int(pre_score * 100)`, so the best candidates get model time first.
3. Each opportunity is committed on its own, so a killed process resumes cleanly (hard rule 5 in `CLAUDE.md`).

Tier 0 only rejects or passes. A soft signal can lower a score, but it never rejects. A rule that raises an exception is logged (`tier0_rule_error` or `tier0_soft_error`) and skipped, so a broken rule keeps roles rather than dropping them.

Uncertainty passes. Hard rule 4 in `CLAUDE.md` says a wrongly rejected role is invisible, while a wrongly kept one costs seconds. That is why the shipped `seniority_floor` blocker tests `seniority_rank(opp.title) >= 0` first (an unknown title ranks -1), and why `stale` and `stale_trigger` test `is not None` before comparing dates.

## The file and where it lives

The shipped default is `kestrel/resources/config/filters.yml`. On first run, `paths.seed_config()` copies it into the config folder, but only when that folder holds no `*.yml` files yet. After that, `paths.config_file("filters.yml")` returns your copy if it exists and the packaged one otherwise. Upgrading Kestrel does not rewrite your copy.

The file is keyed by track, then by group:

```yaml
employment:
  hard_blockers:
    - id: anti_title
      when: "title_contains_any(opp, profile.employment_terms.anti_titles)"
      reason: "Excluded title"
  soft_signals:
    - { id: fresh, when: "age_days(opp.date_posted) <= 3", weight: 0.5 }
consulting:
  hard_blockers: []
  soft_signals: []
```

Hard blockers take `id`, `when` and `reason`. Soft signals take `id`, `when` and `weight` (negative weights are allowed). There is no `verdict` or `destination` field.

Expressions see five names: `opp`, `org`, `profile`, `source` and `settings`. `profile` is the track's block from `profile.yml` as nested attributes (`kestrel/pipeline/profile.py`), so the paths look like `profile.employment_terms.comp_floor_usd`, `profile.must_have` and `profile.requires_sponsorship`. `settings` is the typed settings object, which is where `settings.max_posting_age_days` (default 45) and `settings.consulting.max_trigger_age_days` (default 120) come from (`kestrel/config.py`).

## Shipped rules

Employment hard blockers, in evaluation order: `comp_floor`, `sponsorship`, `clearance`, `anti_title`, `seniority_floor`, `geo`, `stale`.

Employment soft signals: `title_exact` (+2.0), `title_contains` (+1.0), `comp_above_target` (+1.0), `direct_ats` (+0.8), `fresh` (+0.5), `must_have_hit` (+0.5), `comp_unknown` (-0.3), `must_avoid_hit` (-1.0), `staffing_agency` (-1.0), `reposted_often` (-0.8), `likely_ghost` (-1.2).

Consulting hard blockers: `rate_floor`, `too_short`, `excluded_sector`, `geo`, `stale_trigger`.

Consulting soft signals: `pe_backed` (+1.5), `target_size` (+1.0), `target_sector` (+1.0), `recent_trigger` (+1.2), `multi_signal` (+1.5), `no_url` (-0.2).

Most numbers a rule compares against come from your profile or the Core settings tab, not from the file. The Filters tab says as much and notes that the rules' own logic "should not need editing."

## The helper whitelist

Every helper lives in `kestrel/rules/helpers.py` and is registered by name in `build_evaluator()`. Anything not in that dictionary is an unknown symbol.

| Helper | What it does |
|---|---|
| `regex(text, pattern)` | `re.search`; False for non-strings |
| `age_days(value)` | Days since a date or ISO string; returns 999999 for `None` or unparseable |
| `seniority_rank(title)` | 0 to 8 from the ladder in `_SENIORITY`; -1 for unknown |
| `title_contains_any(opp, terms)` | Strict lowercase substring match on the title |
| `title_equals_any(opp, terms)` | Strict lowercase exact match |
| `title_near_any(opp, terms)`, `title_near_equals_any(opp, terms)` | Token-set matching via `kestrel/rules/titles.py`; soft signals only |
| `desc_contains_any(opp, terms)` | Substring match on `description_md` |
| `value_in(value, choices)` | Case-insensitive membership for strings |
| `source_kind_in(source, kinds)` | `value_in` on `source.kind` |
| `comp_max_below(opp, n)`, `comp_max_at_least(opp, n)` | False when either side is `None` |
| `trigger_int_below(opp, key, n)` | Reads an integer from `opp.trigger_data` |
| `org_signal_count(org, days)` | Counts `org.signals` within the window; undated signals count |
| `geo_allows(opp)` | Name matching against the profile's `geo_rules`, never distance |
| `len`, `min`, `max`, `abs` | Plain built-ins |

Every helper is null-safe. A `None` in gives the safe answer out: False for predicates, the 999999 sentinel for `age_days`. Note what that means for `age_days(opp.date_posted) <= 3`: a missing date reads as very old, so the `fresh` bonus does not apply, and the `stale` blocker has its own `is not None` guard for the same reason.

`anti_title` uses strict `title_contains_any`, so it never widens. The near-title helpers (decision `D-TTL-1` in code comments) are for soft signals only, because a wider match in a blocker rejects more roles. If your `filters.yml` was seeded before near titles existed, `_upgrade_shipped_soft()` rewrites the two untouched `title_exact` and `title_contains` lines at load time. Edited rules and all hard blockers are read as written.

`geo_allows` works in order: remote in an allowed or unparsed country passes; an on-site role passes when you listed no on-site states or metros; then state, city alias and `location_raw` substring matches; finally an unknown remote type passes and sets `geo_uncertain`. There is no geocoder in this stack (`CLAUDE.md`).

## Why generator expressions are banned

A rule like `any(t in opp.title for t in profile.target_titles)` is a generator expression, and it is banned. `CLAUDE.md` and SPEC.md section 6.1 now agree with the code on how the ban works. The code comment in `kestrel/rules/helpers.py` notes that `EvalWithCompoundTypes` in simpleeval 1.0.7, which Kestrel needs so that list literals such as `['greenhouse', 'lever']` work in `source_kind_in`, would evaluate a generator expression. So the ban does not rely on simpleeval failing. `check_filters()` runs `_assert_no_comprehensions`, which parses each `when:` with `ast.parse` and rejects `GeneratorExp`, `ListComp`, `SetComp`, `DictComp` and `Lambda` nodes before evaluating anything, at config load and with a message that names the rule. Do not remove or loosen that guard. List and dict literals are allowed. The reasons for the ban are the same either way: the rule language stays small, every list operation is a named and tested helper, and a rule cannot do anything the helpers do not allow.

`tests/test_filters_load.py` guards this. It checks that the packaged file evaluates cleanly, that a generator expression is rejected directly and when wrapped in `max(...)`, that list literals still pass, and that an unknown symbol fails. Keep it green.

## Where the guard runs

`check_filters()` evaluates every rule once against a reference context from `kestrel/rules/sample.py`, built from the fictional example profile. It runs in two places:

- Preflight (`_check_config` in `kestrel/doctor.py`). A failure there is a blocking "Config valid" fail that names the track, group and rule id. See [Preflight and diagnostics](Preflight-and-Diagnostics).
- The test suite.

It does not run on every Tier 0 sweep. At sweep time a bad rule is logged and skipped, which is why preflight matters after you edit the file.

## Add a helper

1. Write a null-safe function in `kestrel/rules/helpers.py`. Accept `None` and wrong types, and return the safe answer instead of raising.
2. Register it in the `functions` dictionary inside `build_evaluator()`. There is no separate registry.
3. Use it from `filters.yml`, and add a call to `tests/test_filters_load.py` or `tests/test_pipeline_tier0.py` so the rule is exercised.
4. If the helper needs a symbol from the profile, populate it in `kestrel/resources/config/profile.example.yml`, because the sample context is built from that file.
5. If the helper backs a hard blocker, check what the operator sees on rejection (next section).
6. Run `uv run --extra dev python scripts/check.py`, as described in [Contributing](Contributing).

Prefer a helper that takes `opp` and a list over one that takes pre-extracted strings. It keeps the YAML short and the null handling in one place.

```python
def desc_mentions_any(opp: Any, terms: Any) -> bool:
    desc = _lower(getattr(opp, "description_md", None))
    if not desc or not terms:
        return False
    return any_substr(desc, terms)
```

## Seeing and overriding a rejection

Settings, Filters tab, shows how many of the last 200 opportunities each hard blocker would reject (`_filter_preview` in `kestrel/web/pages/settings.py`). It is a read-only table. There is no in-app rule editor or expression tester in v0.5.0; you edit `filters.yml` in the config folder.

On a rejected role, `explain_rule()` in `kestrel/web/fit.py` turns `blocker:<id>` into plain words and a "Change it in" link. The mapping is a fixed table, `_RULE_HOME`, keyed by the exact ids of the shipped blockers. A rule id you add yourself shows "Set aside by one of your rules" with a link to Settings, Filters. If you add a blocker, you can add an entry to `_RULE_IDS` and `_RULE_HOME` for a friendlier sentence, but it is optional.

"Score this role anyway" is the per-role override. It queues a `t1` task flagged `tier0_override`, and Tier 1 records `tier0_override.<opportunity id>` in the same commit as its result (`kestrel/services/tier0_override.py`, `kestrel/queue/rescore.py`). A task that dies records nothing. Your rules never change, and later Tier 0 passes skip blockers for that role while still computing its soft score.

None of this touches the outside world. Tier 0 reads postings Kestrel already fetched. Kestrel never submits an application, sends a message or acts on a third-party site for you.

## Related

- [Architecture overview](Architecture-Overview)
- [Adding a job board adapter](Adding-a-Job-Board-Adapter)
- [SPEC.md section 6.1](https://github.com/distantsoil/Kestrelapp/blob/main/SPEC.md)
