# Project Poster: Sample output type in the hub dashboards

- Date: 2026-12-09

- Owner: Anna Krystalli

- Team: TBD

- Status: draft

## Summary

The hub dashboards do not support the `sample` output type, and some hubs now collect only samples. Getting sample forecasts into the dashboards takes:

- **Forecast visualisation**: the forecast data build needs to summarise samples to the quantiles predtimechart plots, and hub-dashboard-predtimechart needs to include targets with sample output, including for hubs with no `horizon` task ID. Plotting sample trajectories later will need changes to predtimechart.
- **Evaluations**: hubPredEvalsData needs to accept sample metrics in `predevals-config.yml` and score them with `score_model_out()`, which can already score samples. predevals needs to display metrics outside its built-in list ([predevals#66](https://github.com/hubverse-org/predevals/issues/66)). Joint metrics will also need each target's compound task ID set from `tasks.json` (hubUtils [#284](https://github.com/hubverse-org/hubUtils/issues/284)) and a way to drop incomplete samples (hubUtils [#342](https://github.com/hubverse-org/hubUtils/issues/342)), both from the subclass work. Scores, joint ones especially, are less reliable when models submit different horizons, and ways to improve this are discussed in [decisions#53](https://github.com/hubverse-org/decisions/issues/53).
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
- **Horizon**: how far ahead a forecast is, whether a hub has a `horizon` task ID or not. In a hub without one, such as Flu MetroCast, it is the number of weeks between `reference_date` and `target_end_date`.
- **Marginal scoring**: scoring each modeling task on its own, ignoring which rows belong to the same sample (for example CRPS).
- **Joint scoring**: scoring whole samples across the task IDs they are joint across (for example the energy score across horizons). Joint scoring will use the compound task ID set in `tasks.json`. If a model's samples are also joint across other task IDs, such as `location`, that dependence is not scored.
- **Sample subclass**: model output converted with `as_model_out_sample()` (hubUtils [#324](https://github.com/hubverse-org/hubUtils/issues/324)). Without a compound task ID set the object is `marginal`; with one it is `joint`.

### Why are we doing this?

- **A hub the lab maintains now collects only samples.** The [Flu MetroCast Hub](https://github.com/reichlab/flu-metrocast) has collected only samples since its 2026-27 season started. Its [dashboard](https://github.com/reichlab/metrocast-dashboard) plots them through its own conversion to quantiles ([metrocast-dashboard#35](https://github.com/reichlab/metrocast-dashboard/pull/35)), and has no scores for the current season.
- **Trajectory plots are requested.** Lauren Meyers has asked for the dashboards to plot sample trajectories.
- **Hubs work around the gap.** Hubs with more complex sample targets have built their own evaluation pipelines and use predevals only for display ([variant nowcast hub](https://reichlab.io/variant-nowcast-hub-dashboard/eval.html)).
- **The scoring already exists.** `hubEvals::score_model_out()` scores samples marginally, and jointly given a compound task ID set ([hubEvals#103](https://github.com/hubverse-org/hubEvals/pull/103)).
- **The subclasses make it tractable.** Sprint C stalled on where the compound task ID set comes from, how to handle incomplete samples, and how values that differ between modeling tasks are handled. The subclass work settles or will settle most of these on the R side (see What do we already know).

### What are we _not_ trying to do?

- Not supporting the `cdf` output type.
- Not visualising joint structure other than trajectories, such as dependence across locations. Trajectories are the only joint visualisation the forecast plots can support.
- Not adding chart types to predevals. Sample metrics use the existing table, heatmap and line plot.
- Not changing the sample format, its submission validation or the compound task ID set rules.
- Not supporting more than one entry of `rounds` in `tasks.json`. The dashboards have only ever supported one ([documented limitation](https://docs.hubverse.io/en/latest/user-guide/dashboards.html#ptc-limitation-rounds)), and changing that would need its own poster.
- Not settling how to compare models that submit different horizons. Marginal and joint scores will carry this limitation. The problem and options for handling it are described in [decisions#53](https://github.com/hubverse-org/decisions/issues/53).
- Not restructuring how evaluation scores are computed and cached. That is covered by the [scalable evaluation computation poster](https://github.com/hubverse-org/decisions/pull/46).

### How do we judge success?

- A step-ahead target with only sample output appears in the forecast visualisation, with the intervals predtimechart offers for quantile targets.
- A target with sample output has marginal scores in the evaluations page, configured in `predevals-config.yml` like any other target.
- A target whose samples are joint across some task IDs can show joint metrics in the evaluations page.
- Sample trajectories can be plotted for targets whose samples are joint across horizons.
- The compound task ID set is read from the hub config. Hub administrators do not repeat it in the dashboard config.
- Incomplete samples are left out of joint metrics, the build log reports how many were dropped for each model, and the rest of the dashboard still builds.
- The dashboards user guide explains which plots and metrics are available for sample targets, that plotted intervals are computed from the samples, and that joint metrics use the compound task ID set in `tasks.json`.

### What are possible solutions?

**Evaluations.** Marginal sample scoring, which needs no compound task ID set and works for any sample output. Joint sample scoring, once hubPredEvalsData can read the compound task ID set from the hub config with `get_compound_taskid_set()` (hubUtils [#284](https://github.com/hubverse-org/hubUtils/issues/284)).

**Forecast visualisation.** Two options, which are not exclusive:

1. **Quantile summaries of samples**, computed when the data are built, which predtimechart would plot as it plots quantile forecasts today. Summaries are marginal, so they need no compound task ID set, and predtimechart itself would not change.
2. **Sample trajectories** (spaghetti plots). These would need samples that are joint across horizons. Each model's forecast JSON has a `target_end_date` array and one array per quantile level (`q0.025`, `q0.5` and so on), aligned by position. Samples could be added the same way, with one array per sample. predtimechart would need to read those arrays and draw each as a line.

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

- **Disaggregation and joint metrics.** A joint metric scores a whole sample, so it cannot be split by a task ID the sample is joint across. Marginal metrics can be disaggregated by any task ID (see the [worked example](#worked-example-flu-metrocast)).
- **Data size.** A sample forecast has one row per sample for each modeling task, often 100 or more, where a quantile forecast typically has 23. Scoring cost and build memory grow with it (see the [scalable evaluation computation poster](https://github.com/hubverse-org/decisions/pull/46)).
- **The forecast visualisation is built in Python.** The subclasses are R, so hub-dashboard-predtimechart cannot use them. Quantile summaries do not need the subclasses, because they are computed from each modeling task's sample values on their own. Trajectories can only be drawn for a target whose samples are joint across horizons. Otherwise, rows with the same sample ID at different horizons are separate draws, and joining them into a line would be misleading. To check this, hub-dashboard-predtimechart will have to read the compound task ID set from `tasks.json` itself.

### What do we need to answer?

**Evaluations**

- **Disaggregating joint metrics.** `disaggregate_by` applies to every metric of a target, but a joint metric cannot be disaggregated by a task ID its samples are joint across. In predevals, a user picks a target, then one metric and one "Disaggregate by" task ID for the heatmap or line plot. When they pick a joint metric and a task ID its samples are joint across, there is no score to plot, and predevals would show an empty plot.

  Two options, both changes to the predevals dashboard. `predevals-config.yml` stays as it is:

  1. Show a message in place of the plot, for example "The energy score covers all target dates together, so it has no score for each target date.", with the dropdowns unchanged.
  2. While that task ID is selected in "Disaggregate by", not offer the joint metric in the "Metric" dropdown, or grey it out with that message as a tooltip. Option 2 is tidier, but options that come and go as users switch disaggregations can be confusing.

  Another approach is rescoring with that task ID added to the compound task ID set, which only works if the samples are also joint across another task ID and gives a different score. See the [worked example](#worked-example-flu-metrocast).

**Forecast visualisation**

- **Where samples are converted to quantiles.**
  - **In Python, in hub-dashboard-predtimechart.** Pros: the forecast data build stays in Python. The conversion is a groupby-quantile in pandas, as in [metrocast-dashboard#35](https://github.com/reichlab/metrocast-dashboard/pull/35), and pandas' default method matches that of `stats::quantile()`, so values would match hubUtils `convert_output_type()`. Cons: a second implementation to keep in step with hubUtils.
  - **In R, with hubUtils `convert_output_type()`.** Pros: one tested implementation. The conversion could run in the hubPredEvalsData-docker image the evaluations build already uses, so R would need no separate install. Cons: the forecast data build would depend on an R step, and pulling the image adds build time. Calling R from Python, with rpy2, would still need R installed.
- **Models that submit both quantiles and samples for one target.** Which of the two does the forecast plot show? Submitted quantiles are the obvious default, as they need no conversion. Alternatively, the hub administrator could set the output type that intervals are computed from in `predtimechart-config.yml`, so that every model's intervals are computed the same way, for example when most models submit only samples:

  ```yaml
  interval_output_type: sample   # quantile (default) or sample
  ```

  A model that submits only one of the two would be plotted from that one. Which output type each metric is computed from is a separate question, which phase 1 answers with a fixed order.

## 👍 Ready to make it

### Proposed solution

Phased, so that each phase is releasable on its own:

1. **Marginal sample scoring.** hubPredEvalsData will offer marginal sample metrics for sample targets, with `sample` added to the transformable output types. predevals will display the new metrics, which are not in its metric catalog yet ([predevals#66](https://github.com/hubverse-org/predevals/issues/66)). The metrics will go in the existing scores table, alongside any quantile metrics (see the [worked example](#worked-example-flu-metrocast)). A metric that more than one output type supports, such as `ae_median`, will be computed from the most direct output type the target has: the matching point output type (`median` for `ae_median`, `mean` for `se_mean`), then `quantile`, then `sample`. The dashboards user guide will document this order. Marginal scores share the limitation for models that submit different horizons, described in [decisions#53](https://github.com/hubverse-org/decisions/issues/53). Needs no subclass work, because `score_model_out()` already scores samples marginally.
2. **Sample summaries in the forecast visualisation.** Samples will be summarised to the quantiles of the offered intervals, in Python or in R (see What do we need to answer?), and hub-dashboard-predtimechart will include step-ahead targets with sample output. It will also need to support hubs with no `horizon` task ID, such as Flu MetroCast, as its config requires a `horizon` column. predtimechart will not change. A legend note, such as "Intervals were computed from samples from the submitted predictive distributions", is optional, and would need a small change to predtimechart. See the [worked example](#worked-example-flu-metrocast).
3. **Joint sample scoring, one compound task ID set per target.** hubPredEvalsData will read the target's compound task ID set, leave joint metrics out of disaggregations by task IDs the samples are joint across, drop incomplete samples and score joint metrics on the rest. When a user selects a joint metric and a task ID its samples are joint across, predevals will either show a message in place of the plot, or not offer the joint metric in the "Metric" dropdown, depending on the option chosen (see What do we need to answer?). A target whose modeling tasks declare different sets will get marginal metrics only, and the build log will report why. Joint scores share the limitation for models that submit different horizons, which relative skill does not correct for in them ([decisions#53](https://github.com/hubverse-org/decisions/issues/53)). Marginal and joint sample scores will need separate count columns. See the [worked example](#worked-example-flu-metrocast) for what this means for Flu MetroCast. Depends on hubUtils [#342](https://github.com/hubverse-org/hubUtils/issues/342) and [#284](https://github.com/hubverse-org/hubUtils/issues/284).
4. **Joint sample scoring, sets that differ between modeling tasks.** Joint metrics for targets whose modeling tasks declare different sets, scored with a set per modeling task. hubPredEvalsData will read model output with `collect_hub()`, which will attach `hub_meta` ([hubData#160](https://github.com/hubverse-org/hubData/issues/160)). Depends on [hubEvals#158](https://github.com/hubverse-org/hubEvals/issues/158) and hubData#160.
5. **Trajectories.** Spaghetti plots in predtimechart, for targets whose samples are joint across horizons. The hub administrator turns them on in `predtimechart-config.yml`:

   ```yaml
   show_trajectories: true
   n_trajectories: 10   # trajectories plotted per model, 10 by default
   ```

   Without `show_trajectories`, the plot shows intervals only. hub-dashboard-predtimechart will add trajectories only for targets whose compound task ID set in `tasks.json` makes the samples joint across horizons, and the build log will report the targets it skipped. If no target qualifies, config validation will fail. `n_trajectories` limits how many of each model's samples are written to the forecast JSON (the first `n_trajectories`, or chosen at random), as the JSON otherwise grows by one array per sample. In the plot, users will switch between intervals and trajectories.
6. **Information on robustness for dashboard users.** Information for dashboard users on how robust the scores are when models submit different horizons, and which metrics are best to focus on, for example a warning. Not defined yet (see [decisions#53](https://github.com/hubverse-org/decisions/issues/53)).

### Scale and scope

- **Team:** TBD.
- **Repositories:** hubPredEvalsData, hubPredEvalsData-docker, predevals, hub-dashboard-predtimechart, hub-dashboard-control-room (if samples are converted in R), predtimechart (reichlab), hubDocs (dashboards user guide, [hubDocs#478](https://github.com/hubverse-org/hubDocs/issues/478)).
- **Dependencies:** phase 1 depends on predevals#66, and phase 2 can start once where samples are converted is decided. Phase 5 can follow phase 2. Phase 3 follows hubUtils#342 and #284 in model-output R3, and phase 4 the model-output R4 milestone. Phase 6 also waits on [decisions#53](https://github.com/hubverse-org/decisions/issues/53).

## Examples

The worked example assumes only the work this poster describes. How to handle models and baselines that cover different horizons is discussed in [decisions#53](https://github.com/hubverse-org/decisions/issues/53).

### Worked example: Flu MetroCast

**The hub.** Since the 2026-27 season (`rounds_idx: 2` in its `tasks.json`), the [Flu MetroCast Hub](https://github.com/reichlab/flu-metrocast) has collected only samples, for two targets: `Flu ED visits pct` and `Flu hosp admits`. Its task IDs are `reference_date`, `target`, `location` and `target_end_date`. There is no `horizon` task ID, and every value of `target_end_date` is optional. Models submit 100 samples for each `reference_date`, `target` and `location`, its compound task ID set, so each sample is joint across `target_end_date`: one trajectory over the dates the model submitted.

**Phase 1: marginal scores.** The administrator lists sample metrics in `predevals-config.yml`, as for any other target:

```yaml
rounds_idx: 2
targets:
- target_id: Flu ED visits pct
  metrics:
  - crps
  - ae_median
  relative_metrics:
  - crps
  baseline: epiENGAGE-baseline
  disaggregate_by:
  - location
  - reference_date
  - target_end_date
```

The scores table has one row per model:

| Column | What it holds |
|---|---|
| `crps`, `ae_median` | The mean over every prediction the model submitted, computed from its samples. |
| `crps_scaled_relative_skill` | CRPS relative to `epiENGAGE-baseline`, over the predictions both models submitted. |
| `n_sample` | The number of predictions scored: one for each location, reference date and target date. |

**Phase 2: forecast plots.** The MetroCast dashboard already converts samples to quantiles and derives `horizon` from `reference_date` and `target_end_date` ([metrocast-dashboard#35](https://github.com/reichlab/metrocast-dashboard/pull/35)). Phase 2 will do the same in the standard dashboard build, so other hubs get it without custom code.

**Phase 3: joint scores.** The administrator adds `energy_score` to the target's metrics:

```yaml
  metrics:
  - crps
  - ae_median
  - energy_score
```

The energy score scores each sample as a whole trajectory, giving one score for each model, location and reference date. The main scores table gains two columns:

| Column | What it holds |
|---|---|
| `crps`, `ae_median`, `crps_scaled_relative_skill`, `n_sample` | As in phase 1. |
| `energy_score` | The mean over every trajectory the model submitted. |
| A count for the energy score (name not decided) | The number of trajectories scored: one for each location and reference date. `n_sample` cannot be reused, as it counts one prediction for each target date. |

The energy score can be disaggregated by `location` and `reference_date` as usual, but not by `target_end_date`, as an energy score covers all of a trajectory's target dates. Depending on the option chosen in What do we need to answer?, picking the energy score with `target_end_date` would either show a message in place of the plot, or not offer the energy score in the "Metric" dropdown while `target_end_date` is selected.

Rescoring with `target_end_date` added to the compound task ID set is not an option here, as MetroCast samples are joint across `target_end_date` only.

In the 12 December round, 10 of the 17 models submitted 4 to 5 weeks, including `epiENGAGE-baseline`, and 7 submitted 27 to 28 weeks. So the `energy_score` column would compare 4 week trajectories with 27 week ones, and relative skill would not correct for it ([decisions#53](https://github.com/hubverse-org/decisions/issues/53)). The config leaves out relative skill for the energy score for this reason.
