# GreenLight NYC: where NYC building-permit time goes

A public, reproducible analysis of 60,386 NYC building-permit jobs that received a first permit between November 19, 2025 and November 18, 2026 (DOB NOW: Build filings, NYC Open Data).

**Status:** slice 1 complete. Full results, method and caveats are in [findings.md](findings.md).

## Key findings

- **The typical job got its first permit 21 days after filing.** But 1 in 10 took 301 days or more.
- **The review route matters most.** Self-certified jobs had a median of 7 days to permit. Jobs reviewed by a DOB examiner had a median of 103 days.
- **Most of that gap holds within the same job type.** For Alterations, the medians are 7 vs. 79 days. With job mix equalized, 75% to 94% of the gap remains. This shows a strong association, not proof that the route causes the delay.
- **About half of an examiner-reviewed job's wait comes after plan approval.** That stage appears in no city performance indicator we found.

## How the numbers were checked

- Every number in `outputs/` is produced by a script in `src/`, and each run records the code version it used.
- Downloads are checked against the city server's own row counts.
- The headline gap was tested for job-mix bias before publication (findings.md, section 8).
- Each city figure is quoted against its source report and page (section 9). That check caught an earlier AI-written summary that had overstated one claim.

## Reproduce

Requires [uv](https://docs.astral.sh/uv/).

```
uv sync
uv run python -m greenlight_nyc_v2.fetch --end 2026-11-18
uv run python -m greenlight_nyc_v2.analyze
```

Raw downloads go in `data/raw/` and are never committed. The city updates the dataset continuously, so a later download may differ slightly.

## How it was built

Analysis designed and directed by Jess Bellissimo. The code was written with Claude Code.

## Next

Survival analysis for jobs still waiting on a permit, and validation of a pre-filing review tool with permit expediters.
