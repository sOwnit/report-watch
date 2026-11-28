# report-watch

An outside check for mustseesales.com. Once a day (15:23 UTC) a GitHub Actions workflow reads the public page `https://mustseesales.com/health/jobs`. The page answers only yes or no, with the names of what is late. If the daily report is missing or unsent, a scheduled job is stale, or the page does not answer, the run fails and GitHub sends its usual failed-run notice.

This repository holds no data, no secrets and no site code.

## Test the notice

Actions, then `report-watch`, then "Run workflow" with `test_failure` ticked. The run fails on purpose, and the notice for a manual run goes to the person who started it.

## Things to know

* GitHub disables scheduled workflows in a public repository after 60 days without repository activity ([docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)). Make a commit before then, or re-enable the workflow under Actions.
* Scheduled runs can start late, and under heavy load GitHub may drop one.
* The check fails until the site serves `/health/jobs`.
