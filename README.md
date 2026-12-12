# oss-pr-review-notes

Notes from reviewing pull requests in open source projects I have worked with. Each note covers one pull request that is already merged: what it changes, what I ran to check it, and what I found.

I am not a maintainer of these projects and the notes were not posted on the pull requests. They are my own reading of the change, written after the fact.

## How I review

- I pin what I read. Every note names the commit it was reviewed at, because code keeps moving after a merge.
- I run the change, not only read it. Where the pull request adds a test, I run that test on the parent commit as well, to see it fail without the fix.
- When the claim is about behavior, I write a small probe and run it on both sides of the change.
- I check what the change does beyond its title: behavior that moved along with the fix, and what a caller sees differently afterwards.
- I say what I did not find. A note that ends with "no gap" lists what was checked to get there.

## Layout

```
reviews/<year>-<month>-<project>-<number>.md
```

The date is the month the pull request was merged. Every note has the same five parts: the link and the commit, what it changes, what I checked, what I found, and a verdict.

## Notes so far

| Pull request | Change | Finding |
|---|---|---|
| [flask #5928](reviews/2026-02-flask-5928.md) | All teardown callbacks run even when one raises | The exception that reaches the caller is now an `ExceptionGroup`, and neither the changelog nor the docs say so |
| [requests #7328](reviews/2026-04-requests-7328.md) | A response no longer appears in its own redirect history | No gap. The new test fails on the parent commit |
| [mlflow #28289](reviews/2026-11-mlflow-28289.md) | A dataset row's trace is no longer scored when `predict_fn` produced none | Correct. Open question on what trace based scorers should do with a missing trace |
