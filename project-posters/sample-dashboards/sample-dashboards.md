# Project Poster: Sample output type in the hub dashboards

- Date: 2026-12-09

- Owner: Anna Krystalli

- Team: TBD

- Status: draft

## Summary

The hub dashboards do not support the `sample` output type, and some hubs now collect only samples. Getting sample forecasts into the dashboards takes:

- **Forecast visualisation**: hub-dashboard-predtimechart needs to include targets with sample output and summarise their samples to the quantiles predtimechart plots. predtimechart will not need to change.
- **Evaluations**: hubPredEvalsData needs to accept sample metrics in `predevals-config.yml` and score them with `score_model_out()`, which can already score samples. predevals needs to display metrics outside its built-in list ([predevals#66](https://github.com/hubverse-org/predevals/issues/66)). Joint metrics will also need each target's compound task ID set from `tasks.json` (hubUtils [#284](https://github.com/hubverse-org/hubUtils/issues/284)) and a way to drop incomplete samples (hubUtils [#342](https://github.com/hubverse-org/hubUtils/issues/342)), both from the subclass work.
- **Documentation**: the dashboards user guide needs to document sample support ([hubDocs#478](https://github.com/hubverse-org/hubDocs/issues/478)).

## ❓ Problem space

### What are we doing?

Support for the `sample` output type in both parts of the hub dashboard:

- **Forecast visualisation**: hub-dashboard-predtimechart, which builds the data, and predtimechart, which plots it.
- **Evaluations**: hubPredEvalsData, which computes scores with hubEvals, and predevals, which displays them.

Neither part supports samples today. hub-dashboard-predtimechart only includes a target if its modeling task has a `quantile` output type, and it only reads quantile rows. hubPredEvalsData has no metrics for `sample`, so config validation rejects every metric listed for a target with only sample output. predevals only displays metrics in its built-in catalog, which has none for samples ([predevals#66](https://github.com/hubverse-org/predevals/issues/66)). The [dashboards user guide](https://docs.hubverse.io/en/latest/user-guide/dashboards.html) states that `sample` is not supported in either.

Sample scoring was scoped as Sprint C of the [eval metrics expansion poster](../eval-metrics-expansion/eval-metrics-expansion.md), which set out to define the scope and challenges first and was not taken further. Since then, the [output-type subclasses of `model_out_tbl`](../model-out-subclasses/model-out-subclasses.md) have settled several of the challenges it raised. This poster builds the dashboard work on top of the subclasses, and depends on the subclass milestones (model-output R1 to R4).

### Key terms

- **Compound task ID set**: the task IDs whose values are fixed within one sample (`compound_taskid_set` in `tasks.json`). The task IDs left out are the ones a sample is joint across.
- **Marginal scoring**: scoring each modeling task on its own, ignoring which rows belong to the same sample (for example CRPS).
- **Joint scoring**: scoring whole samples across the task IDs they are joint across (for example the energy score across target dates).
- **Sample subclass**: model output converted with `as_model_out_sample()` (hubUtils [#324](https://github.com/hubverse-org/hubUtils/issues/324)). Without a compound task ID set the object is `marginal`; with one it is `joint`.

### Why are we doing this?

- **A hub the lab maintains now collects only samples.** The [Flu MetroCast Hub](https://github.com/reichlab/flu-metrocast) has collected only samples since its 2026-27 season started, so its [dashboard](https://github.com/reichlab/metrocast-dashboard) has no forecast plots and no scores for the current season.
- **Hubs work around the gap.** Hubs with more complex sample targets have built their own evaluation pipelines and use predevals only for display ([variant nowcast hub](https://reichlab.io/variant-nowcast-hub-dashboard/eval.html)).
- **The scoring already exists.** `hubEvals::score_model_out()` scores samples marginally, and jointly given a compound task ID set ([hubEvals#103](https://github.com/hubverse-org/hubEvals/pull/103)).
- **The subclasses make it tractable.** Sprint C stalled on where the compound task ID set comes from, how to handle incomplete samples, and how values that differ between modeling tasks are handled. The subclass work settles or will settle most of these on the R side (see What do we already know).

### What are we _not_ trying to do?

- Not supporting the `cdf` output type.
- Not visualising joint structure other than trajectories, such as dependence across locations. Trajectories are the only joint visualisation the forecast plots can support, and they are optional.
- Not adding chart types to predevals. Sample metrics use the existing table, heatmap and line plot.
- Not changing the sample format, its submission validation or the compound task ID set rules.
- Not restructuring how evaluation scores are computed and cached. That is covered by the [scalable evaluation computation poster](https://github.com/hubverse-org/decisions/pull/46).

### How do we judge success?

- A step-ahead target with only sample output appears in the forecast visualisation, with the intervals predtimechart offers for quantile targets.
- A target with sample output has marginal scores in the evaluations page, configured in `predevals-config.yml` like any other target.
- A target whose samples are joint across some task IDs can show joint metrics, and the dashboard only offers disaggregations those metrics allow.
- The compound task ID set is read from the hub config. Hub administrators do not repeat it in the dashboard config.
- Incomplete samples are left out of joint metrics, the build log reports how many were dropped for each model, and the rest of the dashboard still builds.
- The dashboards user guide explains which plots and metrics are available for sample targets, that plotted intervals are computed from the samples, and that joint metrics use the compound task ID set in `tasks.json`.

### What are possible solutions?

**Evaluations.** Marginal sample scoring, which needs no compound task ID set and works for any sample output. Joint sample scoring, once hubPredEvalsData can read the compound task ID set from the hub config with `get_compound_taskid_set()` (hubUtils [#284](https://github.com/hubverse-org/hubUtils/issues/284)).

**Forecast visualisation.** Two options, which are not exclusive:

1. **Quantile summaries of samples**, computed when the data are built, which predtimechart would plot as it plots quantile forecasts today. Summaries are marginal, so they need no compound task ID set, and predtimechart itself would not change.
2. **Sample trajectories** (spaghetti plots). These would need samples that are joint across target dates. Each model's forecast JSON has a `target_end_date` array and one array per quantile level (`q0.025`, `q0.5` and so on), aligned by position. Samples could be added the same way, with one array per sample. predtimechart would need to read those arrays and draw each as a line.

## ✅ Validation

### What do we already know?

#### Sprint C challenges and what the subclasses settle

| Challenge raised in Sprint C | State after the subclass work |
|---|---|
| Where the compound task ID set comes from. Sprint C proposed adding it to the predevals config. | Will be read from `tasks.json` with `get_compound_taskid_set()` (hubUtils [#284](https://github.com/hubverse-org/hubUtils/issues/284)), so the predevals config will not need it. |
| Marginal or joint scoring. | Will be chosen through the metrics a hub administrator lists in `predevals-config.yml`. hubPredEvalsData will score marginal metrics on a `marginal` sample object and joint metrics on a `joint` one. |
| Values that differ between modeling tasks or rounds. | `hub_meta` will hold a compound task ID set per modeling task (hubUtils [#332](https://github.com/hubverse-org/hubUtils/issues/332)), matched to rows with `get_mt_discriminators()` (hubUtils [#353](https://github.com/hubverse-org/hubUtils/pull/353)). [hubEvals#158](https://github.com/hubverse-org/hubEvals/issues/158) will let `score_model_out()` take a different set per modeling task. |
| Incomplete samples. | A sample is incomplete when it lacks rows for some values of a task ID it is joint across. `as_model_out_sample()` errors on incomplete samples, and `trim = TRUE` (hubUtils [#342](https://github.com/hubverse-org/hubUtils/issues/342)) will drop them instead. |
| Sample IDs reused between rounds. | Config validation requires the round ID task ID in the compound task ID set ([hubAdmin#159](https://github.com/hubverse-org/hubAdmin/issues/159)), so samples from different rounds are never one joint draw. |

#### Challenges the subclasses do not address

- **Disaggregation and joint metrics.** A joint metric scores a whole sample, so it cannot be split by a task ID the sample is joint across. For example, Flu MetroCast samples are joint across `target_end_date`: joint scores can be disaggregated by `location` but not by `target_end_date`. Marginal metrics can be disaggregated by any task ID.
- **Unobserved target dates shorten trajectories.** Scoring drops forecasts that have no observation yet. Flu MetroCast samples are joint across `target_end_date`, so last week's round would be scored jointly over one target date and older rounds over all of them. Joint scores over different numbers of target dates are not comparable. Nothing flags this, because every sample loses the same dates and still counts as complete. This only affects samples that are joint across target dates. Samples that are joint across other task IDs, such as `location` for spatial dependence, are not affected.
- **Several output types for one metric.** A model that submits quantiles and samples for one target can be scored by either.
- **Data size.** A sample forecast has one row per sample for each modeling task, often 100 or more, where a quantile forecast typically has 23. Scoring cost and build memory grow with it (see the [scalable evaluation computation poster](https://github.com/hubverse-org/decisions/pull/46)).
- **The forecast visualisation is built in Python.** The subclasses are R. Quantile summaries do not need them, but trajectories would.

### What do we need to answer?

**Evaluations**

- **Disaggregations that cut joint samples.** Should config validation reject a disaggregation by a task ID the samples are joint across, or should the build skip joint metrics for it and report it?
- **Unobserved target dates.** For samples that are joint across target dates, should the dashboard warn that recent rounds are scored over fewer target dates, or leave out samples with fewer target dates than expected?
- **Several output types for one metric.** Which output type is used, and can the administrator choose? For example, `ae_median` can be computed from quantiles or from samples.
- **Where metric choices are checked.** The config schema does not restrict metric names, so an invalid metric is only found when scores are built. Should config validation check metric names against the target's output types and compound task ID set?

**Forecast visualisation**

- **Where samples are converted to quantiles.** In Python, in hub-dashboard-predtimechart, or in R with hubUtils `convert_output_type()`?
- **Models with both quantiles and samples.** Which one is shown? Submitted quantiles are the obvious default.
- **Labelling.** Should predtimechart show that intervals were derived from samples?
- **Trajectories.** Are spaghetti plots in scope for this project, or a follow-on?

## 👍 Ready to make it

### Proposed solution

Phased, so that each phase is releasable on its own:

1. **Marginal sample scoring.** hubPredEvalsData will offer marginal sample metrics for sample targets, with `sample` added to the transformable output types. predevals will display the new metrics, which are not in its metric catalog yet ([predevals#66](https://github.com/hubverse-org/predevals/issues/66)). Needs no subclass work, because `score_model_out()` already scores samples marginally.
2. **Sample summaries in the forecast visualisation.** hub-dashboard-predtimechart will include step-ahead targets with sample output and summarise samples to the quantiles of the offered intervals. predtimechart will not change.
3. **Joint sample scoring, one compound task ID set per target.** hubPredEvalsData will read the target's compound task ID set, validate disaggregations against it, drop incomplete samples and score joint metrics on the rest. A target whose modeling tasks declare different sets will get marginal metrics only, and the build log will report why. Depends on hubUtils [#342](https://github.com/hubverse-org/hubUtils/issues/342) and [#284](https://github.com/hubverse-org/hubUtils/issues/284).
4. **Joint sample scoring, sets that differ between modeling tasks.** Joint metrics for targets whose modeling tasks declare different sets, scored with a set per modeling task. hubPredEvalsData will read model output with `collect_hub()`, which will attach `hub_meta` ([hubData#160](https://github.com/hubverse-org/hubData/issues/160)). Depends on [hubEvals#158](https://github.com/hubverse-org/hubEvals/issues/158) and hubData#160.
5. **Trajectories** (optional). Spaghetti plots in predtimechart, if the questions above put them in scope.

### Scale and scope

- **Team:** TBD.
- **Repositories:** hubPredEvalsData, hubPredEvalsData-docker, predevals, hub-dashboard-predtimechart, predtimechart (reichlab), hubDocs (dashboards user guide, [hubDocs#478](https://github.com/hubverse-org/hubDocs/issues/478)).
- **Dependencies:** phase 1 depends on predevals#66, and phase 2 can start now. Phase 3 follows hubUtils#342 and #284 in model-output R3, and phase 4 the model-output R4 milestone.
