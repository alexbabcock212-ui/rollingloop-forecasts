# Rolling Loop forecasts

The public, timestamped log of every Rolling Loop forecast and its score.

- `forecasts.csv`: one row per forecast (opening weekends, streaming dates, awards), with its
  p10/p50/p90 range or probability, the model version and the time it was made.
- `scores.csv`: one row per scored forecast, with the actual result, its source and the error. A corrected score is a new row with the same `forecast_id`, and the newest row counts.
- `METHOD.md`: the published forecasting and scoring rules.

Rows are append-only: no row is ever edited or deleted. A correction is a new row whose note says
`supersedes <id>`. All timestamps are UTC.

This repository is updated automatically from the Rolling Loop source repo, and every update is
checked to only add rows. Its git history is the audit trail: each commit shows exactly when a
forecast became public.

## Using this data

The forecasts and scores (`forecasts.csv`, `scores.csv`) are free to use, including commercially, under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Rolling Loop" and link to https://rollingloop.ca.
Trade projections quoted in the `inputs` column belong to the outlets named there and are not covered by that licence.
Market prices in `market_at_lock.csv`, and market medians quoted in the `inputs` column of `forecasts.csv`, belong to
the markets they came from and are not covered by that licence.

- Website: https://rollingloop.ca
- Track record: https://rollingloop.ca/track-record
- Charts for press: https://rollingloop.ca/press
- Method: https://rollingloop.ca/method.html

This product uses the TMDB API but is not endorsed or certified by TMDB.
