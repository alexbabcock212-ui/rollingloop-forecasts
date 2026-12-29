# Method: how Rolling Loop forecasts are made, logged and scored

*These rules take effect with the first published forecast on Wednesday, November 4, 2026, and will not be changed retroactively. Any future change applies only to forecasts made after the change is announced here, with its date.*

Rolling Loop publishes forecasts before the outcome is known, keeps every one of them, and scores them in public. This page sets out the rules in advance so that nobody, including us, can move the goalposts later.

## 1. What we forecast

- **Opening weekend box office** for every film opening in **2,000 or more theatres in the US and Canada**.
- The number we forecast is the **Friday-to-Sunday domestic gross (US and Canada)**, in US dollars, as the industry reports it. Thursday-night previews count toward Friday.
- Films opening on a holiday Wednesday are still forecast for their Friday-to-Sunday weekend. A five-day figure may be noted but is not scored.

**Change, November 20, 2026** (applies to awards forecasts made from December 7, 2026; adds Best Picture nomination forecasts; opening-weekend forecasts do not change):

- **What.** For the 99th Academy Awards, whose nominations are announced on January 21, 2027, we forecast the probability that a film is nominated for Best Picture. It is a yes/no forecast (section 4), scored by its Brier score (section 7) against the nominations the Academy announces.
- **Which films.** A film of 2026 gets a forecast if, by the day we make it, it has at least one of these nominations: the Gotham Award for Best Feature, the Critics Choice Award for Best Picture, or a Golden Globe for Best Motion Picture (drama, or musical or comedy). A film with none of them gets no forecast and no number.
- **Model.** `aw_a_v1_logit_cpB`, a logistic regression (`pipeline/forecast_awards.py`) fitted on the 2000 to 2026 ceremonies in `data/curated/precursors.csv`. Its inputs are which of those nominations the film has (the two Golden Globe categories count separately), how many it has, whether it won the top prize at Venice, Cannes or the Toronto festival's People's Choice award, whether the ceremony is 2010 or later, when the Best Picture field widened beyond five, and, for training only, whether the Gotham Awards listed nominees that year (they did not for the 2000 to 2004 ceremonies). Its leave-one-year-out test is in `docs/awards-stage-a-backtest.md`.
- **When.** These forecasts are logged once, after the Golden Globe nominations on December 7, 2026, and before the Academy's nominations; none is logged on or after January 21, 2027. Corrections and withdrawals follow section 5. Any later update, such as one after the guild and BAFTA nominations, will be set out in its own dated note before it is logged.
- **Market price.** The Awards page shows the Polymarket price of each film's "nominated for Best Picture" market beside our probability, from the latest daily snapshot. It is shown for comparison only and is never a model input.

**Change, December 7, 2026** (applies to Best Picture nomination forecasts logged from December 7, 2026; the model does not change): The Golden Globe nominations for Best Motion Picture – Drama and Best Motion Picture – Musical or Comedy that these forecasts use were entered by hand from the Golden Globes' official nominee list, https://goldenglobes.com/nominations/2027, because the Wikipedia page we normally read had not yet listed them under the right year. The hand list is `data/curated/hand_nominations_2027.csv`, and the link is stored with every film's row in `data/curated/contenders_2027.csv`. Every other input comes from the same sources as before. We never collect these lists by automated means.

## 2. Which films get a forecast

Every film opening in **2,000 or more theatres in the US and Canada** that weekend gets a forecast, whatever we expect it to do. We do not skip a film we feel unsure about. A film is left out only if an input the model needs is missing: a theatre count from a published source, an English Wikipedia article and its page views, the film's TMDB record, or, for a sequel, the earlier film's opening. We never estimate a missing input. The 2,000-theatre cut is applied to the theatre count we enter when we make the forecast, taken from a published source, with a link to it stored in the forecast. A film counted under 2,000 theatres at that point gets no forecast, and once the lock has passed we do not add one if the count turns out higher. Withdrawals after a forecast is made are covered in section 5.

**Change, November 9, 2026** (applies to films opening from Friday, November 20, 2026; adds forecasts for limited releases; the rules for films in 2,000 or more theatres do not change):

- **Limited releases get a forecast too.** A film whose theatre count is from 600 to 1,999 when we make the forecast gets an opening-weekend forecast of the same Friday-to-Sunday figure. Sections 2 to 7 apply to it in the same way: the count comes from a published source with the link stored in the forecast, and a film is left out only if an input the model needs is missing. A film counted under 600 theatres gets no forecast.
- **A separate model name.** Limited-release forecasts are logged as `ow_lim_v1_ridge_wiki_clean`. It is the same fitted model as `ow_v1_ridge_wiki_clean`, which was already trained on every film that opened in 600 or more theatres. Only the 80% range differs: it is wider, by a factor of 1.106 on the log scale, because the model's misses on limited releases are wider. The comps benchmark is logged beside each forecast, as for wide films. Other films opening the same weekend still count as competition only if they are in 2,000 or more theatres.
- **The backtest.** On the same walk-forward test (2018–19 and 2022–25), 109 films opened in 600 to 1,999 theatres. The median miss was 33.7%, against 40.7% for the comps benchmark. 77% of actuals landed inside the unwidened 80% range. With the range widened by a factor refitted each year from earlier limited releases only, 83% did. The 1.106 factor used for live forecasts was measured on all 109 films. A model trained only on limited releases did worse than the benchmark (42.2% against 40.5% on the 103 films it could forecast) and is not used.
- **Scored separately.** Limited-release forecasts are scored by the rules in sections 6 and 7 and shown in their own scoreboard table. The headline scoreboard covers only films forecast in 2,000 or more theatres, as before.
- **One forecast model per film per forecast window.** A film is forecast as a wide or a limited release by the count we enter at the time. If a later count crosses 2,000 theatres, the existing forecast stands, and we do not add one from the other model in the same forecast window (the lock week, or 4 to 13, 14 to 27, or 28 or more days before the opening Friday).
- **Withdrawals.** After the lock, a limited-release forecast can be withdrawn only if the release moves or the film opens in fewer than 600 theatres, with a published source. A limited-release forecast whose film opens in 2,000 or more theatres is kept and scored in the limited-release table. A wide forecast whose film drops below 2,000 theatres is still withdrawn under section 5; it is not rescored as a limited release.
<!-- source: docs/backtest-limited.md; models/ow_lim_v1_ridge_wiki_clean.json (range_scale_k, fit_date); pipeline/forecast_ow.py (LIMITED_MIN, LIMITED_FROM, universe, log_rows); pipeline/withdraw.py; pipeline/score.py (scoreboard "limited") -->

**Change, November 16, 2026** (no change to how forecasts are made): For a film listed for a weekend that has no published theatre count yet, the site may show a ballpark range of theatres, labelled as an estimate. It comes from a separate model, `th_v1` (`pipeline/build_th_est.py`), trained on the theatre counts of past openings; its walk-forward test is in `docs/backtest-theatres.md`. The ballpark is never a forecast input, never decides the 2,000- or 600-theatre cut, and is never written to the forecast log. It disappears once a published count is entered. The rule above that we never estimate a missing input is unchanged.

**Change, November 16, 2026, published estimated counts** (applies to forecasts made from November 17, 2026): A theatre count from a published source may be that source's own estimate when no exact count has been published. We use an exact US and Canada count whenever one is published. If none is published by the time we make the forecast, we use an estimate published by a trade outlet or by the film's studio or distributor, with a link to it stored in the forecast. A figure given as "N+" or "about N" is entered as N, and a range as its low end. The forecast log marks each count: the `inputs` field carries `"theatres_basis":"estimate"` for a published estimate and `"exact"` otherwise. The 2,000- and 600-theatre cuts are applied to the figure entered. If an exact count is published before the forecast is logged, it replaces the estimate. Once logged, the forecast stands and is withdrawn only under section 5. Scoring does not change. A film with neither an exact count nor a published estimate gets no forecast, as before. We still never make our own estimate of a missing input: the `th_v1` ballpark in the note above is never a forecast input. Two forecasts logged before this note used published estimates, for the weekend of November 13, 2026: Ebenezer (3,500, from Boxoffice Pro's "3,500+") and How to Rob a Bank (2,700, from a post by The Numbers giving about 2,700). Their log rows do not carry `theatres_basis` and stand as logged.
<!-- source: pipeline/ow_inputs.py (ESTIMATE_NOTE, check_row theatres_basis); pipeline/forecast_ow.py (model_rows); forecasts/inputs/README.md -->

**Change, November 23, 2026, expansions** (applies to forecasts made from November 24, 2026, for films opening from Friday, November 27, 2026):

- **No forecast for an expansion.** A film that has already played a regular run in US theatres in an earlier weekend gets no opening-weekend forecast when it expands, whatever its theatre count. This covers platform releases, awards-qualifying runs and re-releases. Premieres, festival screenings and paid previews in the week of the opening are not a run.
- **How we tell.** The earlier run is shown by the film's earliest US theatrical date on TMDB, or by a published source we store with the film when TMDB misses the run. Where TMDB's date is wrong, we use the date from a published source, as in the November 4 change.
- **Competition.** An expanding film is not counted as another film opening that weekend.
- **Early forecasts.** Films are chosen for early forecasts by their earliest US theatrical date on TMDB, so a run TMDB lists already rules a film out. An early forecast logged for a film later found to be an expansion is withdrawn before the lock.
- **Why.** I Play Rocky went wide in 2,000 theatres on November 20, 2026 after two limited weekends, and TMDB listed only the wide date. It was forecast as a new opening at $4.7 million. That forecast was logged before this note; it stands and is scored as logged. A separate model for expansions may be added later as a new dated Change.
<!-- source: pipeline/forecast_ow.py (EXPANSION_FROM, Expansion, film_raw, competition_known, us_release_from); pipeline/ids.py (country_release); pipeline/forecast_early.py (candidates, film_early); forecasts/inputs/README.md (Expansions, held_<friday>.csv); pipeline/withdraw.py -->

**Change, December 10, 2026, one forecast on our own theatre estimate** (no rule changes; how forecasts are made does not change): The lock-week forecasts for Zero A.D.: The Birth of Christ, opening Friday, December 11, 2026, used a theatre count of 2,500 that was our own estimate, not a published one. When we made the forecast, no exact count and no published estimate had appeared, so under section 2 and the November 16 note on published estimated counts the film should have had no forecast. We entered 2,500, the low end of our own guess of 2,500 to 3,000, applied the 2,000-theatre cut to it, and logged the forecast. That broke the rule that we never estimate a missing input, and we say so here. The three log rows, from `ow_v1_ridge_wiki_clean`, the comps benchmark `ow_v0_comps_clean` and the test model `ow_v2_ef_ridge_wiki_clean`, all logged at 15:50 UTC on December 10, 2026, carry `"theatres_basis":"estimate"`, which in other rows marks a published estimate. Their stored link is a Boxoffice Pro preview that gives an opening range but no theatre count. Because the log is append-only, these forecasts stand as logged and are scored as logged under sections 6 and 7. The rule does not change: a film with neither an exact count nor a published estimate gets no forecast.

## 3. When forecasts lock

- Forecasts are published by **12:00 p.m. Eastern on the Wednesday** before opening (Tuesday for Wednesday openers).
- Each forecast carries a **UTC timestamp** and is written to the public forecast log at the same moment.
- No forecast for a film is accepted once its Thursday previews have begun.

We may also log earlier forecasts, 28 or more, 14 to 27, or 4 to 13 days before the opening Friday. They are scored the same way and shown separately; the headline scoreboard uses only the forecast logged three days or fewer before the opening Friday, which is the Wednesday forecast (the Tuesday forecast for a Wednesday opener).

**Change, November 4, 2026** (applies to forecasts made from November 5, 2026; no forecast had been published before it):

- The lock moves to **12:00 p.m. Eastern on the day before the film opens**: Thursday for a Friday opener, Wednesday for a Thursday opener, and Tuesday for a Wednesday opener. Each film's forecast is published by its own lock, and the forecast and withdrawal rules above that refer to the lock use this time.
- The opening day is the film's US release date on TMDB. Where TMDB's date is wrong, we use the date from a published source and store a link to it in the forecast. A date set this way moves only the lock, never a model input.
- The model's inputs do not move. Page views are still counted up to the Tuesday before the opening Friday (the Monday when TMDB lists the film as opening on the Wednesday), as in the data the model was trained on, and no other input depends on the lock.
- The headline scoreboard still uses only the forecast logged three days or fewer before the opening Friday, which is now the forecast made by the film's lock.
- The market comparison in section 7 uses the latest complete market snapshot taken before the day of this lock.

**Change, November 12, 2026** (applies to early forecasts made from Wednesday, November 18, 2026; adds early opening-weekend forecasts 14 to 18 days before the opening Friday; lock-week forecasts and the headline scoreboard do not change):

- **What it is.** We also log a forecast of the same Friday-to-Sunday figure 14 to 18 days before the opening Friday. It is logged as `ow_t14_ridge_wiki_clean`. It is the same kind of ridge model as `ow_v1_ridge_wiki_clean`, refitted on the same training file without the theatre-count and competition inputs, which are not known that early. We apply no bias correction. No comps benchmark is logged beside it, because the benchmark needs a theatre count.
- **Which films.** A film gets an early forecast only if all of these hold on the day we make it. TMDB lists a US theatrical release (type 2 or 3) on the opening Friday, or on the Wednesday or Thursday before it. Where TMDB's date is wrong, we use a date from a published source with a stored link, as in the November 4 change. The film has an English Wikipedia article with at least 1,000 page views in the 14 days ending the day before the forecast. TMDB gives its genres, runtime and original language. Its distributor is known (next point). For a sequel, the earlier film's opening is known. No theatre count is needed, and no theatre cut applies at this horizon. A film missing any of these gets no early forecast, and we never estimate the input. A missing US rating is allowed, as in lock-week forecasts: the model treats it as no rating.
- **Distributor.** We take it from Wikidata ("distributed by"). We use it only if Wikidata lists exactly one distributor and the model's training data names that company. Otherwise the film gets no early forecast.
- **Page views.** They are counted up to the day before the forecast is made, not up to the Tuesday before the opening. The model was refitted on windows that end that day. If that day's page views are not published yet, the film gets no early forecast.
- **The 1,000-view cut.** In the training file, 95% of the films that opened in 2,000 or more theatres pass it. The file has no film under 600 theatres, so it cannot show how many small releases also pass.
- **The backtest.** We tested each horizon on the walk-forward test used above (each month forecast by a model trained on earlier months, from 2018) and the current training file. The table covers the 442 films that opened in 2,000 or more theatres. Bias is the median of forecast ÷ actual − 1. Range width is the median of P90 ÷ P10. Early rows are the model without a theatre feature. T-28 and T-7 are shown for comparison only; early forecasts are made 14 to 18 days out.

| Horizon | Films | Median miss | Within 30% | 80% range hit | Range width | Bias |
|---|---|---|---|---|---|---|
| Lock week (`ow_v1_ridge_wiki_clean`) | 442 | 31.2% | 47% | 82% | 3.8x | +3.3% |
| T-28 | 442 | 41.0% | 35% | 81% | 6.9x | −20.2% |
| T-16 | 442 | 40.4% | 38% | 81% | 6.3x | −17.0% |
| T-14 | 442 | 40.6% | 39% | 83% | 6.4x | −15.8% |
| T-7 | 442 | 40.1% | 38% | 81% | 6.2x | −13.7% |

- **Against the comps benchmark.** The comps benchmark, given a typical theatre count for the distributor, missed by 52.0% at T-16 and 52.6% at T-14 on the same films. At lock week it missed by 41.3%. The early model missed by less than the benchmark at every horizon tested.
- **Known limits.** An early forecast is less accurate than a lock-week forecast. The median miss at T-16 is 40.4%, against 31.2% at lock week, and the 80% ranges are about 1.7 times as wide. Early forecasts run low: the median is 17% below the actual at T-16. The shortfall is concentrated in forecasts under $20M, where the median is 21% to 25% low. In forecasts of $20M or more it is 5% to 7%. We tested four bias corrections walk-forward. Fitted on 2,000-theatre openers, none met the rule we set in advance (an 80% hit between 78% and 84% overall, and at least 70% in every forecast-size group of 30 or more films). One met it when fitted on every opener, but left the bias at −18%. None is used.
- **Scoring.** Early forecasts are scored by sections 6 and 7 and kept separately from the headline in the scoreboard data. The model's name marks them. They are not part of the limited-release table.
- **Withdrawals.** If a film with an early forecast opens in fewer than 2,000 theatres, we withdraw the forecast under section 5, with a published source for the count. We add the withdrawal row by hand. A film that also has a limited-release forecast is different. Its forecasts, early ones included, can be withdrawn after the lock only if the release moves or it opens in fewer than 600 theatres. Its early forecast then stays and is scored with the other early forecasts. Early accuracy therefore covers mostly films that opened in 2,000 or more theatres, like the backtest above.
- **One original per film.** A film gets one original early forecast per weekend. A correction is a new row marked `supersedes <id>`, as in section 5, and only the original is scored.
<!-- source: docs/horizon-backtest.md ("T-16 for the newsletter", "By film size", "Slate cut", "Early-forecast correction"; current-data rows from pipeline/ow_horizons.py output); models/ow_t14_ridge_wiki_clean.json; pipeline/forecast_early.py (EARLY_MIN_VIEWS, EARLY_MAX_HORIZON, SLATE_DAYS, resolve_distributor, known_inputs, window_dates); pipeline/forecast_ow.py (us_release_from, opening_override, previous_instalment, BUCKETS, log_rows); pipeline/score.py (early_horizons, headline, row_universe); pipeline/withdraw.py (is_limited_film, POST_LOCK_REASONS); .github/workflows/forecast-early.yml -->

**Change, November 27, 2026** (applies to early forecasts made from Wednesday, December 2, 2026; adds early opening-weekend forecasts 28 to 32 days before the opening Friday; lock-week forecasts, the 14-to-18-day forecasts and the headline scoreboard do not change):

- **What it is.** We also log a forecast of the same Friday-to-Sunday figure 28 to 32 days before the opening Friday. It is logged as `ow_t28_ridge_wiki_clean`. It is the model of the November 12 change, refitted on the same training file with page-view windows that end 30 days before the opening Friday. Like that model, it has no theatre-count or competition inputs and no bias correction. No comps benchmark is logged beside it.
- **Which films.** The rules of the November 12 change apply unchanged: the release date, the English Wikipedia article with at least 1,000 page views in the 14 days ending the day before the forecast, genres, runtime and language from TMDB, the distributor from Wikidata, and the earlier film's opening for a sequel. Page views are counted up to the day before this forecast is made.
- **The backtest.** Same test and films as the November 12 note (442 films that opened in 2,000 or more theatres, walk-forward from 2018). At 30 days the median miss was 41.5%. 38% of forecasts were within 30% of the actual, 82% of actuals fell inside the 80% range, the median range width was 6.8x and the median bias was −19.0%. At 32 days the median miss was 41.0% and 82% fell inside the range. The comps benchmark, given a typical theatre count for the distributor, missed by 52.3% at 30 days. We stop at 32 days because the training page views cover only the 60 days before each opening, and the oldest page-view window starts 28 days before the forecast.
- **Known limits.** It is less accurate than a lock-week forecast: a 41.5% median miss against 31.2%, with 80% ranges about 1.8 times as wide. It runs low. The median is 19% below the actual, 34% below in forecasts under $5M, and 8% to 10% below in forecasts of $20M or more.
- **Scoring, withdrawals, one original.** These follow the November 12 change. The forecasts are scored by sections 6 and 7, kept separate from the headline, and marked by the model's name. They are withdrawn the same way under section 5, and a film gets one original per weekend in this window. A film can have both a 28-to-32-day and a 14-to-18-day forecast, and each is scored on its own.
<!-- source: docs/horizon-backtest.md ("T-28 window (task 161)"); models/ow_t28_ridge_wiki_clean.json; pipeline/build_ow_t14.py (--horizon 30); pipeline/ow_horizons.py (T28_RUN_H, T28_MAX_H); pipeline/forecast_early.py (WINDOWS, window_limits); pipeline/forecast_ow.py (EARLY_MODELS, BUCKETS); pipeline/score.py (row_universe, headline); .github/workflows/forecast-early.yml -->

**Change, December 9, 2026, earlier early forecasts** (applies to forecasts made from that date): We add two earlier early-forecast windows. A film opening 57 to 98 days out gets one forecast from `ow_t84_ridge_wiki_clean`, and a film opening 33 to 56 days out gets one from `ow_t56_ridge_wiki_clean`. Each film gets at most one forecast per window. Both are the early model without a theatre feature, fitted for 84 and 56 days out on the same training file. Each model is fitted once and used across its whole window. A film qualifies under the same rules as the T-28 window, except the slate cut: it needs 1,000 English Wikipedia views in the 14 days before the forecast date, or a distributor that is a major studio. On the walk-forward test of 442 films that opened in 2,000 or more theatres, the median miss was 39.0% to 39.9% in the T-56 window and 38.7% to 43.2% in the T-84 window, against 52% to 55% for the comps benchmark, and 79% to 83% of actuals fell inside the 80% range. These forecasts are logged and scored like other early forecasts. The lock-week forecast is still made and remains the headline forecast.
<!-- source: docs/horizon-backtest.md ("T-56 and T-84 (task SEO-11)"); models/ow_t56_ridge_wiki_clean.json; models/ow_t84_ridge_wiki_clean.json; pipeline/build_ow_t14.py (--horizon 56/84); pipeline/ow_horizons.py (FAR_WINDOWS, fit_apply_rows); pipeline/forecast_early.py (WINDOWS, slate rule, --all-fridays); pipeline/forecast_ow.py (EARLY_MODELS); .github/workflows/forecast-early.yml -->

**Change, December 11, 2026, paid early screenings** (applies to forecasts made from December 12, 2026; the lock time and the model do not change): Some films sell tickets for early screenings days before their Thursday previews, such as early-access, fan-event or IMAX "insider" screenings. Dune: Part Three, opening Friday, December 18, 2026, has paid IMAX screenings from December 14.

- **Previews start on the preview day.** For the rule above that no forecast is accepted once a film's Thursday previews have begun, previews begin with the first paid screening on the day before the opening day (Thursday for a Friday opener), at any hour. A paid screening on an earlier day does not stop a forecast from being made up to the film's lock. A paid screening on the preview day that starts before the lock does: the forecast must then be logged before it starts.
- **The opening day does not move.** Early screenings do not change the opening day or the lock in the November 4 change, and they are not an earlier run under the November 23, 2026 note on expansions. Where TMDB lists an early-screening day as the US release date, we use the opening day from a published source, with a link stored in the forecast.
- **Inputs do not change.** Page views are still counted up to the Tuesday before the opening Friday, and no gross from an early screening is ever a model input.
- **Scoring does not change.** The actual is the opening weekend as the studio reports it (section 1 and the November 9, 2026 note on actuals). When the studio includes early screenings in that figure, they are in the actual, as they are in our training data, which takes each opening as reported.
- **Why.** The rule was written for openings whose first paid screenings are the Thursday previews. Read literally, it would leave a film with paid screenings earlier in the week without a lock-week forecast, even though its forecast uses the same inputs as every other film's.
<!-- source: docs/method.md section 1 (Thursday previews count toward Friday) and section 3; pipeline/forecast_ow.py (lock_day, Expansion check, release_overrides.csv); IMAX, "Dune: Part Three Insider Screenings" https://www.imax.com/news/dune-part-three-insider-screenings -->

**Change, December 17, 2026, catch-up early forecasts and hand-entered inputs** (applies to early forecasts made from that date): Two additions, so a film is not left without an early forecast because a run failed or a data source had a gap. First, a catch-up forecast. A film that is 4 to 13 days from its opening Friday and has no live early forecast for that weekend gets one forecast from `ow_t14_ridge_wiki_clean`, the T-14 model, under the same slate rules as the T-14 window. It is logged with its real horizon (for example 8 days) and scored with the early forecasts, never as the headline. The T-14 model was tested at 14 and 16 days out, not closer, so a catch-up forecast uses a model fitted for a longer horizon than the one it is made at. A film gets at most one catch-up forecast per weekend, and none if it already has an early forecast for that weekend. Second, hand-entered inputs. When Wikidata gives no usable US distributor (none, several, or a name we do not recognise) or TMDB gives no runtime, an early forecast may use a value entered by hand in `forecasts/inputs/input_overrides.csv`, with a link to a page that publishes it. The link is stored with the forecast. A usable value from the live source always wins, and a value no page publishes is never estimated: the film stays without an early forecast. The lock-week forecast is still made and remains the headline forecast.
<!-- source: pipeline/forecast_early.py (WINDOWS["catchup"], CATCHUP, read_input_overrides, distributor_for, known_inputs); forecasts/inputs/input_overrides.csv; forecasts/inputs/README.md ("Early-forecast input overrides") -->

## 4. What a forecast contains

- **P50**: our central estimate. The actual should land above it half the time and below it half the time.
- **P10 to P90**: an 80% range. If we are well calibrated, about 8 in 10 actuals land inside it.
- **Model version**: which model produced the number, so changes to the model can be tracked.

A forecast is a probability statement, not a promise. A single miss outside the range is expected about 2 times in 10. A pattern of misses is what matters, and the scoreboard shows the pattern.

For yes/no questions, such as whether a film will be nominated for an award, a forecast is a single probability instead of a range.

## 5. The forecast log is append-only

- The log lives in a public GitHub repository. Its full history, including every timestamp, is visible to anyone.
- Rows are **never edited or deleted**.
- A correction is a **new row** marked `supersedes <id>`. The original stays visible, and **only the original forecast is scored**.
- If a film's release moves or it drops below 2,000 theatres after we forecast it, we add a row marking the forecast **withdrawn**, with the reason. Withdrawn forecasts stay in the log but are not scored.
- Before a film's lock, a forecast can be withdrawn for any reason. The withdrawal and its reason stay in the public log. After the lock, a forecast can only be withdrawn if the release moves or the film opens in fewer than 2,000 theatres, with a published source. Once any forecast for a film's weekend has been scored, none of that film's forecasts can be withdrawn, for any reason; a scored miss stays on the scoreboard.

## 6. What we score against

- The **studio-reported weekend actual published on Monday**, not Sunday's estimate.
- Each actual is logged with its source and the time we recorded it.
- If a studio later revises the Monday figure, we keep the Monday figure for scoring.

## 7. How we score

For each forecast:

- **P50 error**: how far the central estimate was from the actual, as a percentage of the actual.
- **Range hit**: whether the actual landed inside the P10 to P90 range.
- **Brier score** (yes/no forecasts only): (probability − outcome)², where outcome is 1 if it happened and 0 if not. Lower is better; always guessing 50% scores 0.25.

Across the season, the scoreboard shows:

- **Median P50 error** for all scored forecasts.
- **Range hit rate**, which should be close to 80%. Much higher means our ranges are too wide; much lower means we are overconfident.
- **Comparisons**: where we have matched a prediction market (Kalshi or Polymarket) to the opening, the This Weekend page shows the market's implied median beside our forecast, from the latest complete market snapshot taken before the lock day. When a newer model version goes live, the older version keeps running alongside it so the two can be compared on the same films.

**Every forecast is scored, including the misses.** We do not remove or hide forecasts that went badly.

**Change, November 29, 2026, track record page** (no change to how forecasts are made or scored): The scoreboard is now the track record page, at rollingloop.ca/track-record. It is built by `pipeline/build_track_record.py` from the scores that `pipeline/score.py` writes, and it lists every scored lock-week forecast, misses included. It adds two views of the same scores:

- **By film size.** Scored films are grouped by their actual opening: under $25 million, $25 million to $75 million, and $75 million or more, the bands of our size backtest (`pipeline/backtest_by_size.py`). Each group shows the range hit rate and the median P50 error of our forecast and of the comps benchmark, on the same films. A group with no scored films shows no figures.
- **Against the trades.** Where a trade outlet published an opening-weekend forecast for a film before 00:00 UTC on its opening Friday, we may enter it by hand, with a link to the page that published it, in `data/curated/trade_forecasts.csv`. Only that outlet's latest such forecast for the film counts. We show whether the actual landed inside the outlet's range and inside ours, on the same films. We show the outlet's miss only when it published a single figure; we never turn a range into a single figure. We never collect these forecasts by automated means.

**Change, December 18, 2026, Zero A.D. actual** (no change to how forecasts are made): On December 15 we scored Zero A.D.: The Birth of Christ on $14,024,467, which was Sunday's studio estimate, not the Monday figure section 6 requires. The Monday figure is $14,436,128. We added a corrected score for each of its four forecasts; the first scores stay in the log, and the newest score for a forecast is the one that counts. No range result changed. Each actual is now marked as a Monday figure or a Sunday estimate, and only a Monday figure is scored.
<!-- source: forecasts/inputs/actuals_2026-12-11.csv; pipeline/score.py (check_actual, run); pipeline/forecast_ow.py (latest_scores) -->

**Change, December 22, 2026, seasons** (no change to how forecasts are made or scored): The track record page now also shows our results by season. A season is a calendar quarter, and a film belongs to the season its opening Friday falls in. Season 1 is January to March 2027; films that opened before January 1, 2027 count only in the all-time figures. The all-time view stays as it was.

- **What a season shows.** The range hit rate and the median P50 error of our published lock-week forecasts for that season's films, and every one of those forecasts, misses included. Films in 600 to 1,999 theatres are listed separately, as in the all-time view.
- **Models on the same films.** For films in 2,000 or more theatres with a published lock-week forecast, a v1 forecast and a comps benchmark, we show each model's range hit rate and median P50 error on exactly those films. The newer model, v2, is shown only when it has a forecast for every one of them.
- **When a season appears.** A season is listed once the first lock-week forecast for one of its films is scored, and past seasons stay available.
<!-- source: pipeline/seasons.py; pipeline/score.py (season_blocks, same_films_block); pipeline/build_track_record.py (season_view) -->

## 8. Data sources

- Film details and release dates: TMDB. *This product uses the TMDB API but is not endorsed or certified by TMDB.*
- Attention data: Wikipedia page views from the Wikimedia API.
- Market prices: public data from Kalshi and Polymarket.
- Weekend actuals: studio-reported figures, as published.
- Training data for the opening-weekend model: past opening grosses and theatre counts from English Wikipedia: film articles and its lists of weekly number-one films. Where Wikipedia gives no theatre count, or a figure that published reports contradict, we entered it by hand from a published news report and kept the link to that report. Films that opened in a few theatres before going wide, and releases whose studio did not report grosses, are left out.

We do not use scraped data from sites that do not permit it.

**Change, November 5, 2026** (adds a backtest result; no rule changes): We tested the opening-weekend model walk-forward: each month of 2018–19 and 2022–25 was forecast by a model trained only on films that opened before that month (2020–21 are not in the data). On the 442 films that opened in 2,000 or more theatres, the median miss was 31.6%, against 41.7% for the comps benchmark, and 80% of actuals landed inside the 80% range.
<!-- source: docs/horizon-backtest.md, results table row 1 (lock week) -->

**Change, November 9, 2026** (applies to forecasts made from November 10, 2026; no rule changes): We corrected the opening-weekend model's training data and refit the model. A hand check of flagged films against published reports changed 17 opening grosses and 3 theatre counts and added 43 films that opened in 600 to 1,999 theatres, so the training file went from 706 films to 749. On the same walk-forward test, the median miss on the 442 films that opened in 2,000 or more theatres went from 31.6% to 31.2%, against 41.3% for the comps benchmark (41.7% before), and 82% of actuals landed inside the 80% range (80% before). The model keeps its name, `ow_v1_ridge_wiki_clean`. Forecasts logged before November 10, 2026 came from the earlier fit and are not changed. The corrections and the link to each source are listed in `research/task113b/overrides.csv`.
<!-- source: docs/backtest-v1-refit.md, "Before and after" table; models/ow_v1_ridge_wiki_clean.json fit_date -->

**Change, November 9, 2026** (applies to weekend actuals logged from November 9, 2026; no change to how forecasts are made): A weekend actual is entered by hand from a page that publishes the studio-reported figure, and the link to that page is stored with the actual. That page can be a trade report or a box-office site's film page, such as The Numbers or Box Office Mojo. We never collect actuals or other data from these sites by automated means.
<!-- source: forecasts/inputs/README.md (Monday actuals); pipeline/score.py (actual_source) -->

**Change, November 23, 2026, v1 decision** (no rule changes; how forecasts are made does not change): We are keeping `ow_v1_ridge_wiki_clean` as the published opening-weekend model. The plan set before launch was that it would replace the comps benchmark only if it beat it in the backtest, and it did in every year tested. The comps benchmark, `ow_v0_comps_clean`, stays logged beside each lock-week forecast and is scored the same way, so the two can be compared in public. These are the year-by-year results of the walk-forward test described in the November 5 and November 9 (model refit) notes above, for the 442 films that opened in 2,000 or more theatres:

| Year | Films | Median miss, model | Median miss, comps benchmark | Actuals inside the model's 80% range |
| --- | --- | --- | --- | --- |
| 2018 | 82 | 28.4% | 37.3% | 84% |
| 2019 | 93 | 30.8% | 39.5% | 83% |
| 2022 | 49 | 35.9% | 51.5% | 78% |
| 2023 | 68 | 35.5% | 51.8% | 82% |
| 2024 | 79 | 29.6% | 39.2% | 82% |
| 2025 | 71 | 30.4% | 38.9% | 79% |
| All | 442 | 31.2% | 41.3% | 82% |

- **Known weakness.** The model under-forecasts the biggest breakouts. On the 50 films that opened above $75 million, the median forecast was 37% below the actual, and 70% of actuals landed inside the 80% range. Grouped by the size of the forecast instead, it is close to unbiased: on the 31 forecasts of $75 million or more, the median forecast was 4% below the actual, and 97% of actuals landed inside the range.
- **Live results so far.** As of November 17, 2026, four lock-week forecasts had been scored, for the weekends of November 6 and 13. The median miss was 18.0% for the model against 15.0% for the comps benchmark, and all four actuals landed inside both 80% ranges. All four of the model's forecasts were below the actual. Four films are too few to compare the two models. The scoreboard has the latest results.
<!-- source: decision rule docs/phase1.md ("v1 replaces it only after it beats v0 in the backtest"); year table docs/backtest-v1-refit.md "By year" (after columns), recomputed 2026-11-23 from rolling-loop-data clean/backtest_v1_clean.csv with pipeline/ow_model.py score() (2,000+ theatres, category regular); weakness docs/backtest-by-size.md 2,000+ tables (Actual $75M+, Forecast $75M+); live results forecasts/scores.csv rows scored 2026-11-10 and 2026-11-17, data/public/scoreboard.json headline (as_of 2026-11-17); benchmark pipeline/forecast_ow.py log_rows, pipeline/score.py -->

**Change, December 8, 2026, shadow model** (applies to forecasts for films opening from Friday, December 11, 2026; the published model and the headline scoreboard do not change): Beside each lock-week forecast for a film in 2,000 or more theatres, we also log a forecast from a test model, `ow_v2_ef_ridge_wiki_clean`. It is not the published forecast and is not shown on the weekend or film pages. It is scored the same way and listed by model on the scoreboard. It changes `ow_v1_ridge_wiki_clean` in two ways:

- **Big films.** A film entered at 3,800 or more theatres is forecast by a ridge model of the same kind. That model is trained only on the 165 training films that opened in 3,800 or more theatres. Other films keep v1's forecast.
- **Recent misses.** The forecast is then moved by half the median miss, on the log scale, of the 20 most recent films in 2,000 or more theatres that opened at least 7 days before the film's Friday.
    - Their actuals are entered by hand, as in the November 9 actuals note.
    - For films up to November 20, 2026, the misses come from a test set of 2026 openings built after the fact. After that, they come from our own logged lock-week forecasts.
    - If an actual in that window is missing, no test-model forecast is logged for that weekend's films.
- **Why.** On 65 films that opened in 2,000 or more theatres in 2026, up to November 20, v1 had not been trained on any of them. Its median miss was 39.6%, and its median forecast was 31.7% below the actual. The test model's figures were 33.4% and 11.0% below. On the walk-forward test it matched v1 (31.2%). These 2026 films also helped choose it from 11 candidates, so its 2026 figures are partly in-sample. The logged forecasts are the real test. The tests are in `docs/backtest-big-films.md`.
- Any switch of the published model will be set out in its own dated note before it applies.
<!-- source: model models/ow_v2_ef_ridge_wiki_clean.json (built by pipeline/build_ow_ef.py: big n_train 165, check block n 65 / median miss 33.4% / bias -11.0%); v1 2026 figures (n 65, 39.6%, bias -31.7%), walk-forward 31.2% and "11 candidates" from docs/backtest-big-films.md, Round 2; logging pipeline/forecast_ow.py (SHADOW_MODEL, SHADOW_FROM, shadow_drift, add_shadow); actuals data/curated/ow_actuals.csv; scoring pipeline/score.py (role "other", by_model) -->

**Change, December 12, 2026, new published model** (applies to lock-week forecasts for films opening from Friday, December 18, 2026): For films in 2,000 or more theatres, the published forecast now comes from `ow_v2_ef_ridge_wiki_clean`, the test model described in the December 8 note. `ow_v1_ridge_wiki_clean` is still logged and scored beside it. Forecasts for earlier weekends keep v1 as their published forecast.

- **Why.** v1 has forecast most 2026 openings too low. The test results are in the December 8 note. Only one film had been logged with the new model before this decision, and its result was not yet known, so the decision rests on those tests.
- **If it can't run.** If the new model can't make a forecast, for example because a recent actual is missing, v1's forecast is the published one for that film.
<!-- source: rule pipeline/forecast_ow.py (EF_PUBLISHED_FROM, published_wide); scoreboard roles pipeline/score.py (role); tests docs/backtest-big-films.md, Round 2 -->

## 9. Conflicts of interest

- **We do not trade** on any prediction market for a film or award we forecast.
- Rolling Loop is an independent project. It is not affiliated with any studio, distributor, exhibitor or prediction market, and receives no payment from them for forecasts.
- Nothing on this site is financial or investment advice.

## 10. File formats

The public log uses two CSV files.

The public, append-only copy of `forecasts.csv` and `scores.csv` is at https://github.com/alexbabcock212-ui/rollingloop-forecasts, and its commit history shows when each row became public.

**`forecasts.csv`** (one row per forecast; append-only)

| column | meaning |
|---|---|
| `forecast_id` | unique id, e.g. `opening_weekend-2026-11-06-<tmdb_id>-h2-ow_v0_comps_clean` |
| `created_utc` | when the forecast was logged (ISO 8601, UTC) |
| `model_version` | e.g. `ow_v0_comps_clean` |
| `target` | `opening_weekend`, or a yes/no target such as `oscar_bp_nom` |
| `tmdb_id` | TMDB film id |
| `title` | film title |
| `event_date` | the date the outcome happens (Friday of the weekend, or the announcement date) |
| `horizon_days` | days between `created_utc` and `event_date` |
| `p10`, `p50`, `p90` | US dollars, for dollar targets only; empty otherwise |
| `prob` | probability from 0 to 1, for yes/no targets only; empty otherwise |
| `status` | `active`, or `withdrawn` |
| `supersedes` | id of the row this corrects, or empty |
| `inputs` | short JSON of the model's main inputs |
| `note` | short reason for a correction or withdrawal, or empty |

**`scores.csv`** (one row per scored forecast)

| column | meaning |
|---|---|
| `forecast_id` | matches `forecasts.csv` |
| `actual_usd` | Monday studio-reported weekend gross |
| `outcome` | 1 or 0 for yes/no targets; empty otherwise |
| `actual_source` | where the actual came from |
| `actual_logged_utc` | when we recorded the actual |
| `p50_error_pct` | (P50 − actual) ÷ actual × 100 |
| `in_range` | `true` if P10 ≤ actual ≤ P90 |
| `brier` | (prob − outcome)², for yes/no targets; empty otherwise |
| `scored_utc` | when the score was written |

## 11. Where this model struggles

**Change, December 5, 2026, where this model struggles** (no change to how forecasts are made or scored): The published opening-weekend model, `ow_v1_ridge_wiki_clean`, has three known weak spots. We name them here so that a forecast can be read with them in mind.

- **Very big openings.** The model forecasts the biggest openings too low. In the walk-forward test described in the November 5 and November 9 (model refit) notes in section 8, 31 films in 2,000 or more theatres opened above $100 million. The model forecast 29 of them too low, by a median of 40%, and 19 of the 31 actuals landed inside its 80% range. A test model aimed at this, `ow_v2_ef_ridge_wiki_clean`, is logged beside it from December 11, 2026, as set out in the December 8 shadow model note in section 8.
- **Expansions.** A film that played a limited run before going wide looks to the model like a new opening. I Play Rocky went wide on November 20, 2026 after two limited weekends and was forecast at $4.7 million. Since the November 23 expansions note in section 2, such films get no forecast.
- **Sequels with no earlier opening on file.** The model uses the opening weekend of a sequel's earlier instalment when it has one. Our record of earlier openings starts with films that opened in 2016, so a sequel whose earlier instalment opened before then is forecast like an original. In the walk-forward test, the 66 such sequels missed by a median of 36.8%, against 29.2% for the 319 originals. Sequels whose earlier instalment was on file missed by about as much, 36.3%.
- **On film pages.** A film's page shows a one-line note when its published forecast comes from `ow_v1_ridge_wiki_clean` and the theatre count entered is 3,800 or more, the size at which the test model switches to its big-film model. The note is worked out from the forecast's logged inputs. It changes no forecast, and it also shows on pages of forecasts logged before this note.
- When the big-film fix or a new model changes this picture, a new dated note will be added here.
<!-- source: big openings docs/backtest-by-size.md "Actual $100M+ (2,000+ theatres, regular)" (31 films, under-called 29 of 31, median miss 40.2%, range hit 61%), from rolling-loop-data clean/backtest_v1_clean.csv via pipeline/backtest_by_size.py; shadow model pipeline/forecast_ow.py (SHADOW_MODEL, SHADOW_FROM); expansions pipeline/forecast_ow.py (EXPANSION_FROM, Expansion) and the I Play Rocky figure from the November 23 expansions note; sequels docs/backtest-sequel.md "Sequel: no previous part in data" (66, 36.8%), "Original" (319, 29.2%), "Sequel: previous part in training data" (57, 36.3%), data start = earliest date in $OW_MODEL_DIR/franchise_prev.json (2016-01-15), pipeline/forecast_ow.py previous_instalment; film-page note pipeline/why.py (caveat_sentence, BIG_THEATRES), pipeline/build_weekend.py (caveat_of), pipeline/build_film_pages.py (render), js/03-detail.js (fdCaveat) -->

**Change, December 12, 2026, very big openings** (applies to lock-week forecasts for films opening from Friday, December 18, 2026): The new published model, `ow_v2_ef_ridge_wiki_clean`, still forecasts very big openings too low, but by less. In the same walk-forward test it forecast 26 of the 31 films that opened above $100 million too low. Its median miss on those films was 34%, against 40% for v1, and 21 of the 31 landed inside its 80% range, against 19. A film's page shows a one-line note about this when its published forecast comes from this model and the theatre count entered is 3,800 or more.
<!-- source: docs/backtest-big-films.md candidate E+F, per-film output of pipeline/backtest_big.py (--csv), backtest part, 2,000+ theatres, regular, actual $100M+: 31 films, 26 low, median miss 34.4%, 21 in range (v1: 29 low, 40.2%, 19 in range); film-page line pipeline/why.py (caveat_sentence) -->

**Change, December 26, 2026, sequels with no earlier opening on file** (a clarification; no change to how forecasts are made or scored): The December 5 note above says these sequels have an earlier instalment that opened before 2016. That is true of most of them, but not all. Of the 66 in the walk-forward test, 47 have no earlier instalment that opened in US cinemas after 2015. Another 7 follow films released in 2020 or 2021, years our training data leaves out, such as Dune: Part Two. The last 12 follow films from 2016 or later that were missing from our training data by mistake, such as Black Panther: Wakanda Forever. We found the mistake in an audit of the training data and have built a corrected copy, but the published models have not been refitted on it. Live forecasts do not treat sequels like those in the last two groups as originals. If the earlier film opened in 600 or more theatres in 2016 or later and its opening is not on file, we enter it by hand from a published source or make no forecast.
<!-- source: docs/training-audit.md "Sequels with no earlier opening on file"; research/task199/results.md Part C (66 = 47 + 7 + 12; Search for SquarePants is counted in the 47, its 2020 predecessor had no US cinema release); live rule pipeline/forecast_ow.py previous_instalment (MissingParts), data/curated/franchise_overrides.csv, data/curated/franchise_checked.csv -->

**Change, December 26, 2026, walk-forward scores and franchises** (a clarification; no change to how forecasts are made or scored): The walk-forward scores we publish for `ow_v1_ridge_wiki_clean` and `ow_v2_ef_ridge_wiki_clean` on films in 2,000 or more theatres are somewhat flattering. One model input is whether a film belongs to a franchise, and the test read it from TMDB's current list. Some first films therefore counted as franchise films because of sequels made years later. When the test instead counts a film as a franchise film only if an earlier film in its series was already out, the median miss on the same 442 films is 34.8% for `ow_v1_ridge_wiki_clean`, against the published 31.2%, and 33.1% for `ow_v2_ef_ridge_wiki_clean`, also against 31.2%. That stricter test ignores sequels already announced when a film opened, so it may overstate the problem. Live forecasts read the list before the film opens, so their scores are not flattered in this way. The early models and the limited-release model use the same input and have not been re-tested.
<!-- source: docs/training-audit.md "The franchise input (leakage)"; research/task199/results.json, original data, backtest, 442 films: v1 31.2% -> 34.8%, v2 31.2% -> 33.1% with the franchise input dated; research/task199/rerun199.py -->

**Change, December 28, 2026, a corrected test score** (a correction to a published score; no change to how forecasts are made or scored): The December 8 note above says the median miss of `ow_v2_ef_ridge_wiki_clean` on 65 films from 2026 was 33.4%. It is 34.6%. The model moves each forecast by half the median miss of the 20 most recent films. When only some of a weekend's films fit in those 20, our test and our live forecasts chose between them in different ways. The test now chooses the way the live forecasts always have. On the walk-forward test the median miss is 31.3%, not 31.2%. The figures for `ow_v1_ridge_wiki_clean` are unchanged: 39.6% on the 2026 films and 31.2% on the walk-forward test. We also tested dropping this step and setting its strength from past results. Neither did better by the rule we set in advance, so the step stays as it is.
<!-- source: docs/backtest-drift.md; pipeline/drift.py (used by pipeline/forecast_ow.py shadow_drift and pipeline/backtest_big.py drift_median); research/task200/results.json, keep rule committed in 54967ce -->

**Change, December 28, 2026, films with more than one market** (applies to films opening from Friday, January 1, 2027; no change to how forecasts are made or scored): Prediction markets sometimes list several sets of ranges for one film's opening weekend. Until now we showed no market median for those films, as with Avengers: Doomsday and Dune: Part Three. From now on we use one set. We take the latest day before the lock day on which any of the sets has a complete snapshot. Among the sets complete on that day, we use the one with the most trading whose median falls inside a range with both a low and a high end. If none does, we show no median. A market on two films' combined total is never used for either film. A market that names a film by the part of its title before a colon now counts as that film's market, if it closes within six days of the weekend's Friday. Medians already logged, and films logged without one, stay as they were.

**Change, December 28, 2026, a market test model** (applies to forecasts for films opening from Friday, January 8, 2027; the published model and the headline scoreboard do not change): Beside each lock-week forecast for a film in 2,000 or more theatres, we also log a forecast from a test model, `ow_blend_half_market_clean`, when the film has a prediction market median logged at its lock. It is not the published forecast and is not shown on the weekend or film pages. It is scored the same way and listed by model on the scoreboard.

- **How it is made.** Its P50 is halfway, on the log scale, between our published P50 and the market median. Its P10 and P90 sit at 75% of our forecast's distances from its P50, also on the log scale. The market median is the one in `market_at_lock.csv`, from the last complete day before the lock day.
- **When there is none.** A film with no usable market median gets no test forecast. If the published forecast is corrected before the lock, the test forecast is corrected too.
- **Why.** On 60 past films with a market, going halfway cut the median miss from 38.2% to 26.8%. On the 33 from January to November 2026, which were not looked at before the rule was set, it went from 38.5% to 27.0%. The market median alone did better still, at 17.0% on all 60. The tests are in `docs/backtest-blend.md`.
- **What stays the same.** Our published opening-weekend forecast uses no market prices. Any change to that will be set out in its own dated note before it applies.
<!-- source: docs/backtest-blend.md; research/task149/results.json, rule committed in 1818e2a; pipeline/log_blend.py (BLEND_MODEL, BLEND_FROM, WEIGHT, WIDTH), run by .github/workflows/forecast.yml after pipeline/log_market.py; scoring pipeline/score.py (role "other", by_model) -->

**Change, December 29, 2026, the trades' projection becomes an input** (applies to lock-week forecasts for films opening from Friday, January 15, 2027): For films in 2,000 or more theatres, the published forecast now comes from `ow_v3_proj_ridge_wiki_clean` when a trade outlet has published a projection of the film's opening weekend. It starts from that projection, corrects it, and weighs in our own model. Most of the number is the trades'. We changed this because our own model kept missing by too much.

- **How it is made.** P is the middle of the projected range and B is the P50 of our own model, `ow_v2_ef_ridge_wiki_clean` (or `ow_v1_ridge_wiki_clean` when that one can't run). On the log scale, the forecast is P, moved about 15% of the way toward B, raised a little for big projections and lowered for small ones, and lowered when the projection covers more than three days. The P10 and P90 are the 10th and 90th percentile of this method's past misses. The exact numbers are in `models/ow_v3_proj_ridge_wiki_clean.json`, and may be fitted again before January 15.
- **Which projection.** We use the latest projection of the US and Canada opening published by the film's lock day: Deadline's if there is one, else Variety's, else another trade outlet's. We may read it on a page that quotes the outlet. We use a three-day figure when one is given. It is entered by hand, never collected by automated means. The outlet, the numbers, the date and the link are stored in the forecast.
- **When there is none.** A film with no published projection keeps our own model's forecast as its published one.
- **Still logged.** Both of our own models and the comps benchmark are logged and scored beside it, so anyone can see what we would have said without the trades. The market test model described in the December 28 note keeps starting from our own model's forecast.
- **Against the trades.** From these films on, that comparison (section 7) is no longer between two independent forecasts.
- **Why.** On 652 films from 2018 to November 2026, each forecast using only earlier films, the median miss went from 32.0% to 22.9%. On the 434 with a projection it went from 31.5% to 19.8%; the projection alone missed by 22.5%. The method was chosen on these same films, so expect a somewhat smaller gain. On ten films we forecast in November and December 2026, the median miss was 37.3% as published and would have been 21.0%. The projection alone would have missed by 13.7%. The tests are in `docs/backtest-projection.md`.
<!-- source: docs/backtest-projection.md; research/task147/results.json; pipeline/log_projection.py; pipeline/ow_model.py projection_layer; pipeline/forecast_ow.py (PROJECTION_MODEL, PROJECTION_FROM, published_wide) -->
