# Project Poster: Sample IDs in combined model output

- Date: 2026-11-09

- Owner: Anna Krystalli

- Team: TBD

- Status: draft

## ❓ Problem space

### What are we doing?

Making sample IDs usable once model output from several models and rounds is combined, and setting out which tools need what from them. A sample ID identifies a joint draw only within one submission file. Downstream tools that combine files either need the compound task ID set to tell samples apart, or need IDs that are unique in the combined data.

The poster proposes two pieces:

- **The compound task ID set as metadata.** The sample subclass of `model_out_tbl` (hubUtils [#344](https://github.com/hubverse-org/hubUtils/pull/344)) records the compound task ID set as an attribute, and scoring reads the dependence structure from it. Scoring needs no new IDs.
- **Opt-in recasting** of sample IDs, for two uses: giving samples IDs that are unique across models and rounds, so combined data has no collisions; and bringing samples of mixed or coarser dependence structure to a unified compound task ID set, as ensembling needs. After the second, each ID is one draw under that compound task ID set, so tools no longer need the compound task ID set as metadata to use the data. It builds on `reindex_samples()` (hubUtils [#328](https://github.com/hubverse-org/hubUtils/issues/328)) and is available in `collect_hub()`.

### Key terms

- **Sample ID**: the `output_type_id` of a row of output type `sample`. All rows that share a sample ID form one joint draw.
- **`model_tasks` entry**: one entry of a round's `model_tasks` in `tasks.json`, with its own task IDs and output type settings, including its compound task ID set.
- **Compound task ID set**: the task IDs whose values are fixed within one sample (`compound_taskid_set` in the config). The task IDs left out are the ones a sample is joint across.
- **Compound modeling task**: the rows of one model that have the same combination of compound task ID values, that is, one value for each task ID in the compound task ID set ([docs](https://docs.hubverse.io/en/latest/user-guide/sample-output-type.html#compound-modeling-tasks)). In a round with `round_id_from_variable: true`, the compound task ID set includes the round ID task ID, so a compound modeling task is within one round (see What do we already know). hubValidations identifies each one in its check output by `compound_idx`. A sample covers one compound modeling task, or several when it is coarser than the compound task ID set.
- **Coarser sample**: a sample that is joint across more task IDs than the compound task ID set leaves out, and so covers several compound modeling tasks.
- **`joint` object**: sample output converted with `as_model_out_sample()` and a compound task ID set (hubUtils #344). Its class includes `joint`, and it stores the compound task ID set in its `compound_taskid_set` attribute.
- **Recasting**: replacing the sample IDs of a `model_out_tbl` with new IDs, after the data is read.

### Why are we doing this?

Each problem below names the tools it affects.

- **Sample IDs collide once data is combined.** Teams reuse the same IDs across models and rounds, so combined data can have the same ID for unrelated draws. Each consumer works around this on its own. hubEnsembles prefixes sample IDs with the model ID (`make_sample_indices_unique()`). hubEvals keeps the model ID in each forecast unit it passes to scoringutils (hubEvals [#101](https://github.com/hubverse-org/hubEvals/issues/101)). Neither tool separates rounds explicitly. Rounds stay apart only when the compound task ID set the tool is given includes the round ID task ID, and neither tool checks that it does.
- **Combined data does not stand on its own.** With the compound task ID set as metadata, a sample is identified by the model ID, the round ID, the compound task ID values and the sample ID together. That works inside R, where the subclass carries the compound task ID set. When the data is used outside R, or by a tool that does not read the attribute, an ID reused across compound modeling tasks reads as one sample. Recasting to a unified dependence structure addresses this. Unique IDs alone do not.
- **Ensembling needs samples split to the compound task ID set.** When component samples are coarser than the compound task ID set, `linear_pool(n_output_samples = )` gives output samples that cover compound modeling tasks unevenly (hubEnsembles [#205](https://github.com/hubverse-org/hubEnsembles/issues/205)). Splitting coarser samples to the compound task ID set before ensembling avoids this.

### What are we _not_ trying to do?

- Not changing submitted data, and not requiring a new ID format in submissions. `collect_hub()` and other read paths do not rewrite sample IDs unless asked to.
- Not detecting compound task ID sets from data. The compound task ID set is declared in the config, or given explicitly.
- Not allowing sample IDs to be shared across `model_tasks` entries. That is a hub config and validation change, and a separate piece of work.

### How do we judge success?

- Model output combined across models and rounds can be scored with the configured compound task ID set, without recasting.
- Combined model output can be recast deterministically to IDs that are unique across models and rounds, in `collect_hub()` or as a separate step, whatever IDs were submitted. In the character and hash formats, a recast ID depends only on the sample's own model, round, submitted ID and, when a compound task ID set is given, compound task ID values, so outputs recast separately combine without collisions.
- Model output whose samples are coarser than the configured compound task ID set, or mix coarseness within a `model_tasks` entry, can be recast to a unified compound task ID set before ensembling.
- hubEnsembles uses the shared recasting function instead of `make_sample_indices_unique()`.
- An ensemble submitted back to a hub has sample IDs that pass the hub's validation, including, in hubs with character sample IDs, an ensemble built in separate calls and bound together.

### What are possible solutions?

Scoring reads the dependence structure from the compound task ID set stored on the sample subclass, so it needs no new sample IDs. Where IDs themselves have to carry more, sample IDs are recast after the data is read, not at submission. Recasting has two modes: unique IDs across models and rounds, or, given a compound task ID set, a unified dependence structure. See Proposed solution.

## ✅ Validation

### What do we already know?

**What downstream tools use.** Checked against the code on 2026-12-01.

- scoringutils takes the joint structure from `joint_across`, the task IDs left out of the compound task ID set. Within each group of rows it scores as one multivariate forecast, it pairs draws by row order, not by `sample_id` ([scoringutils #1284](https://github.com/epiforecasts/scoringutils/issues/1284)). hubEvals will order rows by sample ID before scoring (hubEvals [#163](https://github.com/hubverse-org/hubEvals/issues/163)).
- `as_model_out_sample()` (hubUtils #344) identifies a sample by `model_id`, the compound task ID values and `output_type_id`, and stores the compound task ID set in the `compound_taskid_set` attribute. It errors when a sample does not have rows for every combination of values of the task IDs left out of the compound task ID set, within its compound modeling task. One compound task ID set describes every row of the object.
- hubEnsembles' `linear_pool()` takes the compound task ID set as an argument. With `n_output_samples`, it draws that many samples for each combination of compound task ID values, divided evenly among the models that provided samples for it. It then prefixes each sample ID with the model ID (`make_sample_indices_unique()`), and renumbers numeric IDs as consecutive integers. The component sample IDs are kept, so a coarser component sample that was drawn in only some compound modeling tasks keeps one ID across them (hubEnsembles #205).
- For rounds with `round_id_from_variable: true`, hubAdmin requires the round ID task ID in every sample compound task ID set ([hubAdmin #182](https://github.com/hubverse-org/hubAdmin/pull/182), merged). For rounds with `round_id_from_variable: false`, the round ID is only in the model output file name, so collected rows cannot always be linked to their round. How to record it is under discussion: a `round_id` column added at collection (hubData [#167](https://github.com/hubverse-org/hubData/issues/167)), or requiring every round to take its round ID from a declared `round_id` task ID (hubAdmin [#189](https://github.com/hubverse-org/hubAdmin/issues/189)).
- hubValidations accepts coarser samples and validates them per compound modeling task (hubValidations #403).

**What hubs submit today.** Of the 28 hubs listed on hubverse.io (configs fetched 2026-11-05), 15 accept samples and 11 have received them. A scan of their submitted sample IDs (all rounds for most hubs, recent rounds for the largest):

| Hub | Type, `max_length` | Typical IDs | Samples per ID string | Models with an ID in several compound modeling tasks |
|---|---|---|---|---|
| CDCgov covid19-forecast-hub | character, 15 | `AK_100` | 9.4 | 3 of 9 (across targets) |
| CDCgov rsv-forecast-hub | character, 15 | `AK_100` | 5.0 | 3 of 8 (across targets) |
| FluSight | character, 15 | `AK_1`, `AK00`, `US800` | 6.8 | 1 of 13 |
| flu-metrocast | character, 20 | `S1`, `s001`, `colorado-springs100` | 2.1 | 12 of 15 |
| variant-nowcast-hub | character, 15 | `AZ1`, `CA00`; the hub ensemble uses `UGA-multicastCA100` (over `max_length`) | 7.2 | none since a compound task ID set was configured |
| variant-nowcast-model-dev-retro | character, 15 | `UT20` | 12.9 | no set configured |
| BDBV | integer | `1` to `100` | 22 | 10 of 11 |
| four scenario modeling hubs | integer | none: `output_type_id` is `NA`, and samples are identified by `run_grouping` and `stochastic_run` | 1.6 to 2.3 | not comparable |

"Samples per ID string" is the number of distinct (model, round, ID) combinations per distinct ID, so each ID string stands for that many unrelated samples once data is combined. An ID in several compound modeling tasks is either a coarser sample or a reused label, and the data cannot tell which. Some teams already put the location into the ID by hand, as in `AK_100`, which starts with a state abbreviation.

### What do we need to answer?

- **Feedback on the lookup table attribute** (see Recasting).

## 👍 Ready to make it

### Proposed solution

#### The compound task ID set as metadata

Scoring and other tools that work inside R read the dependence structure from the compound task ID set, which `as_model_out_sample()` stores on the object. Within a `joint` object, a sample is identified by `model_id`, the compound task ID values and `output_type_id`, so scoring needs no recasting. A `joint` object can still be recast with `reindex_samples()`, which reads the compound task ID set from its attribute (see Recasting).

One compound task ID set describes every row of an object. Where model output combines `model_tasks` entries with different compound task ID sets, a unified compound task ID set can usually be applied to all rows. For example, a hub has one `model_tasks` entry per target, each with the compound task ID set `reference_date` and `location`. For both targets together, `reference_date`, `location` and `target` is a unified compound task ID set, because no sample has rows for both targets. When `as_model_out_sample()` rejects a compound task ID set, its error proposes one under which every sample is complete, where one exists.

Where no unified compound task ID set exists, the user can divide the data into subsets by hand, choosing subsets that can each be converted with a unified compound task ID set of their own. No function does this for them currently. A user can also divide the data on purpose, to score subsets under different dependence structures (eg focusing on scoring only coarser samples using a coarser compound task ID set).

#### Recasting

`reindex_samples()` in hubUtils (extending #328) replaces the sample IDs of a `model_out_tbl`. It has two modes, one for each use of recasting.

In the example, a hub's rounds take their round ID from `reference_date` (`round_id_from_variable: true`), and its compound task ID set is `reference_date` and `location`. For round `2025-01-04`, `team1-model` submits sample `7` with rows in locations `US` and `01`, so the sample is coarser than the compound task ID set.

| `location` | submitted ID | unique IDs | unified dependence structure |
|---|---|---|---|
| `US` | `7` | `team1-model_2025-01-04_7` | `team1-model_2025-01-04_US_7` |
| `01` | `7` | `team1-model_2025-01-04_7` | `team1-model_2025-01-04_01_7` |

- **Unique IDs, without a compound task ID set.** A new ID is the model ID, the round ID and the submitted ID. The sample keeps one ID in both locations, as submitted, so no dependence is lost. The ID alone does not fix the dependence structure. Given the configured compound task ID set, a tool treats the two rows as two samples, one per location. Given `reference_date` only, it treats them as one draw across both locations. Downstream use therefore still needs a single compound task ID set.
- **A unified dependence structure, with a compound task ID set.** A new ID is the model ID, the compound task ID values and the submitted ID. The round ID is added when the round ID task ID is not in the compound task ID set. The sample is split into one sample per location, with a message that dependence beyond the compound task ID set was dropped. Each new ID is one draw under that compound task ID set, so downstream tools can use the data without it. This is what ensembling over the configured structure needs. When the input is a `joint` object, the compound task ID set is read from its attribute.

`reindex_samples()` returns readable character IDs, as in the table, by default (`format = "character"`). This applies to submitted integer IDs too. Readable IDs are often longer than a hub's `max_length`, which is 15 to 20 characters in the hubs scanned above, so output that is submitted back to a hub, such as an ensemble, needs one of two other formats:

- **`format = "hash"`** gives, as the whole ID, a hex hash of the same parts as the readable ID, `hash_length` characters long, 12 by default. The IDs are deterministic, like readable IDs, so parts of an ensemble built in separate calls, for example one per target, bind together without collisions. The caller chooses `hash_length` to fit the hub's `max_length`. With 12 characters and 20,000 distinct samples in one file, the chance that any two IDs collide is below one in a million. Output submitted back to a hub with `type: integer` sample IDs cannot use it, because a hex hash contains letters. Recasting for use in R, such as in `collect_hub()`, can use any format, whatever the hub's sample ID type.
- **`format = "integer"`** gives consecutive integers, which fit any hub's `type` and `max_length`. The numbers depend on the rest of the table, so an ensemble has to be reindexed in one call: parts reindexed separately get the same IDs.

`collect_hub()` gains an opt-in argument that recasts while collecting, using each `model_tasks` entry's configured compound task ID set when splitting. hubData attaches these config values to collected data (hubUtils [#310](https://github.com/hubverse-org/hubUtils/issues/310)), so `reindex_samples()` can read them without the hub config. hubEnsembles replaces `make_sample_indices_unique()` with `reindex_samples()`, split to the compound task ID set (hubEnsembles #205).

```r
reindex_samples(
  model_out_tbl,
  compound_taskid_set = NULL,
  round_id_col = NULL,
  format = c("character", "hash", "integer"),
  hash_length = 12L
)
```

- **`compound_taskid_set`**: `NULL` to keep samples as submitted, or a character vector of task IDs to split to. The attribute of a `joint` object is used when this is `NULL`.
- **`round_id_col`**: `NULL` for the hub's round ID column, following the rule in hubUtils #310.
- **`hash_length`**: the number of hex characters in a hashed ID. Used only with `format = "hash"`.
- Rows of other output types are returned unchanged.

**Lookup table (for feedback).** `reindex_samples()` could store a lookup table as an attribute, `sample_id_lookup`, with one row per recast sample: the new ID, `model_id`, the round ID, the submitted ID and, when a compound task ID set was given, the compound task ID values. It traces each recast sample back to the submitted draw without parsing the new ID, which is not reliable because submitted IDs can contain `_`. A coarser sample that was split appears as several new IDs for one submitted ID. Tools outside R do not read the table, and a CSV file does not keep it. A column with the submitted ID would travel with the data, but it is a column a `model_out_tbl` does not otherwise have.

#### Functions

| Function | Package | Does |
|---|---|---|
| `as_model_out_sample()` | hubUtils (#344) | Records the compound task ID set of joint sample output. Unchanged by this poster. |
| `reindex_samples()` | hubUtils (#328, extended) | Recasts sample IDs, with or without splitting to a compound task ID set, as readable, hashed or integer IDs. |
| `hub_hash()` | hubUtils | Hashes the parts of a recast ID (model ID, round ID, compound task ID values and submitted ID) to a fixed-length hex string, for `format = "hash"`. |
| `collect_hub()` | hubData | Gains an opt-in argument that recasts while collecting. |

#### Alternatives considered

- **Hashed sample IDs at submission**, generated by teams, with the hash covering the model, the round and the compound task ID values. Beyond what recasting gives, a hash would record the compound task ID set a team intended for each sample. That needs a schema setting, every hub raising `max_length` and teams generating IDs with the tool, and it does not apply to data already submitted. `format = "hash"` in `reindex_samples()` is a different, smaller thing: a hash used only to shorten recast IDs.
- **Integer reindexing as the default.** Its IDs depend on the rest of the table, so outputs reindexed separately can collide when combined. It stays as `format = "integer"`, for hubs with integer sample IDs.
- **Detecting compound task ID sets from data.** The compound task ID set is declared in the config, or given explicitly.

### Visualize the solution

```
hubUtils
  ├── as_model_out_sample()    records compound_taskid_set (#344)
  ├── reindex_samples()        new IDs from model + round + submitted ID,
  │                            plus compound task ID values when given a
  │                            compound task ID set; format "character",
  │                            "hash" or "integer"
  └── hub_hash()               fixed-length hex hashes, for format "hash"

hubData
  └── collect_hub()            opt-in recasting, compound task ID sets
                               from config values attached at collection (#310)

consumers
  ├── hubEvals                 scores joint objects; orders rows by
  │                            sample ID (#163)
  └── hubEnsembles             reindex_samples() split to the compound task
                               ID set before pooling (#205); "hash" or
                               "integer" for output submitted to a hub

```

### Scale and scope

- **Team:** Anna Krystalli (owner); others TBD.
- **Repos touched:** hubUtils, hubData, hubEnsembles, hubDocs.
- **Phasing:** (1) `reindex_samples()` in hubUtils; (2) recasting in `collect_hub()` and hubEnsembles.
- **Dependencies:** hubUtils #344 for the sample subclass; hubUtils #310 for the compound task ID sets attached to collected data.
- **Related work, all open unless noted:**
  - hubUtils [#328](https://github.com/hubverse-org/hubUtils/issues/328): reindex sample IDs in a `model_out_tbl`.
  - hubUtils [#344](https://github.com/hubverse-org/hubUtils/pull/344) (PR): `as_model_out_*()` constructors.
  - hubUtils [#310](https://github.com/hubverse-org/hubUtils/issues/310): config-derived values per `model_tasks` entry, attached to collected data.
  - hubData [#167](https://github.com/hubverse-org/hubData/issues/167): add a `round_id` column when rounds do not share a round ID task ID.
  - hubAdmin [#189](https://github.com/hubverse-org/hubAdmin/issues/189): require every round to take its round ID from a declared `round_id` task ID.
  - hubEnsembles [#205](https://github.com/hubverse-org/hubEnsembles/issues/205): `linear_pool()` output samples cover compound modeling tasks unevenly.
  - hubEvals [#101](https://github.com/hubverse-org/hubEvals/issues/101): validation of `compound_taskid_set` for sample scoring.
  - hubEvals [#163](https://github.com/hubverse-org/hubEvals/issues/163): `as_scoringutils_forecast()` methods on the subclasses.
  - scoringutils [#1284](https://github.com/epiforecasts/scoringutils/issues/1284): multivariate sample scores pair draws by row order.
  - hubValidations [#403](https://github.com/hubverse-org/hubValidations/pull/403) (merged): validate samples per compound modeling task and accept coarser samples.
  - hubValidations [#404](https://github.com/hubverse-org/hubValidations/pull/404) (PR): allow samples of different coarseness within one `model_tasks` entry.
