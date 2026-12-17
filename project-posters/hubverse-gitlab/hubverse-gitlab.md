# Project Poster: Hubverse tooling on GitLab

- Date: 2026-10-12

- Owner: Anna Krystalli

- Team: Anna Krystalli, Ruarai Tobin (ACEFA), Matthew Cornell, Nicholas Reich

- Status: approved

## ❓ Problem space

### What are we doing?

Make the hubverse CI tooling usable by a hub hosted on GitLab. Today it depends strictly on github.com. The immediate driver is ACEFA, whose hub runs on a university GitLab instance and who have offered to do the porting work with us.

The work has two strands:

1. **A GitLab port of the hubverse CI workflows.** The validation workflows in [hubverse-actions](https://github.com/hubverse-org/hubverse-actions) (config, submission and target data validation, with the merge request comment that reports results) rewritten as GitLab CI pipelines, merged upstream and maintained as part of the hubverse.
2. **Hosting and distribution.** A place to keep, version and test the GitLab pipelines, and a way for a hub on a self-managed GitLab instance to install them.

### Why are we doing this?

**A hub needs it now.** ACEFA runs its hub on a university-hosted GitLab instance, where the hubverse workflows cannot be used because they have no GitLab version. ACEFA's offer to do the porting work is a good opportunity to do it together.

**Other hubs will face the same constraint.** Data sovereignty requirements are becoming more common for public health data. A hub subject to them cannot use github.com, and an institutional GitLab instance is the usual alternative. Setting a hub repository up on GitLab is simple enough, with automated tools for moving one, but without GitLab versions of the workflows the hubverse is not an option for such a hub.

**It removes a single-vendor dependency.** All hubverse CI runs on GitHub Actions and installs third-party actions from the GitHub marketplace. A second forge will be a check that the tooling is not coupled to one provider, and GitLab is the forge preferred by a part of the open source community that should be able to use hubverse tools.

### What are we _not_ trying to do?

- Not porting functionality that is not core or that no hub has asked for. Each GitLab version would be a second copy for the hubverse team to maintain, so the port will cover only the validation workflows. The AWS upload workflow (`hubverse-aws-upload`) and the dashboard will stay GitHub only until a hub needs them (see Alternatives considered for the dashboard).
- Not building a general multi-forge abstraction over the CI tooling. The port will target GitLab. GitHub Enterprise Server is out of scope. It runs GitHub Actions, so the existing workflows should largely work there, and any gaps are a separate, smaller piece of work.
- Not changing what the validation checks do. The R and bash logic in hubValidations and hubverse-actions that decides what passes and fails will stay as it is. The port will cover the wrapper layer: pipeline YAML, the merge request comment, and the few places where our code calls the GitHub API or relies on GitHub runner conveniences.
- Not solving institutional access administration. Onboarding external collaborators onto an institutional GitLab instance is for the hosting institution to manage. It can be a significant administrative load, and a hub admin should plan for it.
- Not addressing cloud storage. Mirroring hub data to S3 for a hub with data residency requirements is a separate piece of work. A regional bucket in the hubverse account with cross-account roles, as suggested by AWS, is one candidate design, and a GitLab hub would need a non-GitHub route to assume the role in any case.

### How do we judge success?

- A hub on a self-managed GitLab instance can run config, submission and target data validation, with the same checks and the same results report on a merge request that a GitHub hub gets on a pull request.
- A hub admin can install and update the GitLab pipelines with an effort comparable to installing the GitHub workflows today, and without the hubverse team's involvement.
- ACEFA runs the ported pipelines on its hub.
- The port is not specific to ACEFA. A hub whose instance cannot reach the internet, and can only mirror, can install it by following the documented mirroring route.
- The port is maintained by the hubverse, versioned and released alongside the GitHub workflows, and is not a fork maintained by one hub.
- Changes to shared R code made for the port (hubValidations) are forge neutral and do not degrade the GitHub path.

### What are possible solutions?

#### CI port

GitLab has no marketplace of actions. A job is a script running in a container image, so each third-party action we use is either built in or becomes a few lines of shell. Our pipelines would be templates with declared inputs, the closest GitLab analogue to our composite actions. A hub could pull them in two ways, by URL or from the instance's catalog, and both would run in a public R image. Inputs work with either, so the choice is only about how a hub fetches the template.

##### Templates pulled by URL or project

A hub's `.gitlab-ci.yml` pulls a template in by URL from any reachable host (`include: remote:`, which can point straight at the GitHub repository) or from another project on the same instance (`include: project:`). The hub's own file can be as short as:

```yaml
include:
  - remote: https://gitlab.com/hubverse/hubverse-actions/-/raw/v1.2.0/gitlab/validate-submission.yml
```

or, from a mirror at `gitlab.example.edu/hubverse/hubverse-actions` on the hub's own instance:

```yaml
include:
  - project: hubverse/hubverse-actions
    ref: v1.2.0
    file: gitlab/validate-submission.yml
```

##### Templates published as CI/CD components

The same template, published with a version to the instance's CI/CD catalog, where hubs can find it. A hub would reference it by name and version, with inputs validated against the template's declaration:

```yaml
include:
  - component: gitlab.example.edu/hubverse/hubverse-actions/validate-submission@1.2.0
    inputs:
      hub_path: .
```

##### Installing R and packages

Each job would start from a public R image, such as `rocker/r-ver`, and install hubValidations with pak. GitLab's `cache:` would keep the installed packages between runs. This is what the GitHub actions do today with `setup-r` and the package cache.

##### Custom validation dependencies

A hub whose custom validations need extra packages would name them in an `extra_packages` input in pak notation, as with the GitHub action, and the job would install them before validation runs. This would need the runner to reach a package repository. An `extra_repositories` input, as on the GitHub action, would point pak at an internal CRAN mirror or Posit Package Manager instead of the public ones, or at r-universe for hubverse development versions. pak's `git::` notation fetches a package from the institution's own GitLab:

```yaml
include:
  - component: gitlab.example.edu/hubverse/hubverse-actions/validate-submission@1.2.0
    inputs:
      extra_repositories: ["https://ppm.example.edu/cran/latest", "https://hubverse-org.r-universe.dev"]
      extra_packages: ["any::mycustompkg", "git::https://gitlab.example.edu/acefa/validations.git"]
```

Note that a hub whose runners cannot reach a package repository can instead build its own image with hubValidations and the extra packages installed, and pass it as the image input.

#### Merge request file listing

`validate_pr()` and `validate_target_pr()` in hubValidations list changed files through the GitHub API. `git diff --name-status` against the target branch reports the same file name and status (added, modified, removed, renamed) on any forge, with no API or token. A GitLab merge request pipeline runs on the source branch and exposes the merge base SHA, so no fetch is needed when the clone reaches back that far. Both runners clone shallowly by default, so the wrapper may need to fetch the base commit first.

## ✅ Validation

### What do we already know?

Earlier scoping notes (2026-10-02) read the hubverse-actions, hubValidations and hubverse-infrastructure sources. The GitLab statements below were checked against GitLab documentation on 2026-10-12.

**How each GitHub Action we use maps to GitLab.**

| Action | GitLab equivalent |
|---|---|
| `actions/checkout` | Built in. The runner clones the repository before the job starts. |
| `r-lib/actions/setup-r` | Not needed. Set `image:` on the job to an R image. |
| `r-lib/actions/setup-r-dependencies` | No direct equivalent. `pak::pak()` with a `cache:` entry, or packages baked into a custom image. |
| `actions/upload-artifact`, `actions/download-artifact` | Built in via `artifacts:`. |
| `actions/github-script` | None. Each use would become a `curl` or `glab` call against the GitLab API. |
| `aws-actions/configure-aws-credentials` | `id_tokens:` plus `aws sts assume-role-with-web-identity`. Not needed in the first phase. |

**What is GitHub-specific in our own code.**

- hubValidations: `validate_pr()` and `validate_target_pr()` call the GitHub pull request files endpoint and use only the file name and status from the response. Everything downstream is forge neutral.
- hubverse-actions: `pr-comment` and `resolve-pr` are `actions/github-script` calls. `resolve-pr` would be unnecessary on GitLab, because a merge request pipeline knows its merge request IID. The two-stage comment flow (`validate-submission-comment`) relies on the `workflow_run` trigger, which GitLab does not have.
- Runner conveniences: `GITHUB_STEP_SUMMARY`, `GITHUB_OUTPUT` and the `::error::` and `::notice::` workflow commands appear in the action YAML and in `validate.R`.
- hubCI installs workflows from hubverse-actions GitHub releases.
- The Dependabot template has Renovate as its GitLab counterpart.

The R and bash scripts are already separate from the action YAML. The port will therefore be confined to the wrapper layer, apart from the small change to `validate.R` in phase 1 item 4.

**GitLab behaviour that shapes the design.**

- A CI/CD component can only be referenced from the same GitLab instance. Using a GitLab.com component on a self-managed instance requires mirroring the component project there.
- The job token (`CI_JOB_TOKEN`) can read merge request notes but cannot create them. Posting the results comment needs a project access token stored as a CI/CD variable.
- A merge request pipeline from a fork runs in the fork by default, with the fork's variables. A parent project member can run it in the parent project instead, with the parent's variables, after accepting a warning.
- CI/CD for external repositories (Premium and Ultimate) pull mirrors a GitHub repository and runs GitLab pipelines on its pushes and pull requests. It reports each pipeline's status back on the GitHub pull request. Connecting it needs a GitHub token with the `repo` and `admin:repo_hook` scopes (checked against GitLab documentation on 2026-12-01).

**ACEFA's instance** (answers from Ruarai Tobin on the first review).

- GitLab Community Edition 19.4.2.
- Runners have full internet access, so templates, packages and images need no mirroring in.
- Project access tokens can be created by the hub's own administrators.
- All submitters are members of the hub project.

### What do we need to answer?

Nothing outstanding. ACEFA's answers are recorded above.

## 👍 Ready to make it

### Proposed solution

Phased, with later phases started only as a hub needs them. ACEFA will lead the pipeline work and the hubverse team will review it. The hubverse team will make all changes to the R packages.

**Phase 1: minimum GitLab port.**

1. The file listing in hubValidations taken from `git diff`, so `validate_pr()` and `validate_target_pr()` will work on any forge (hubverse). A new `base_ref` argument will select it. Without it, the functions will list files through the GitHub API as today, so the GitHub actions will not change.
2. A GitLab version of the results comment, posting to merge request notes with a project access token (ACEFA).
3. Pipeline templates for config, submission and target data validation, running in a public R image with a package cache, with the `extra_packages` and `extra_repositories` inputs for custom validation dependencies (ACEFA).
4. Small changes to the shared `validate.R` scripts so they also run on GitLab. Today they print GitHub's error annotations (`::error::` lines) and write a job summary to a file only GitHub provides. After the change, when running on GitLab, they will print plain error messages instead and skip the job summary (hubverse).
5. A check in hubverse-actions CI that a change to a GitHub action also updates its GitLab template (hubverse, see Maintenance).

Config validation is the smallest piece and the natural starting point.

The pipelines will assume submitters are members of the hub project, which is the normal case on an institutional instance. A merge request pipeline will then run in the hub project with its variables, and the results comment will be posted in a single stage. GitLab runs a merge request pipeline from a fork in the fork, without the hub project's token. Validation will still run and the pipeline status will show on the merge request, but no comment will be posted. Supporting non-member submitters properly is left until a hub needs it.

**Phase 2: hosting and distribution** (hubverse).

6. An application to the GitLab for Open Source programme for the `hubverse` group on GitLab.com, to get pull mirroring and CI/CD for external repositories (see Hosting and distribution).
7. The `hubverse` group on GitLab.com holding mirrors of hubverse-actions and of the two CI test hubs, `ci-testhub-simple` and `ci-testhub-target`.
8. Automated tests of the GitLab templates on each pull request to hubverse-actions, with the result reported on the pull request (see Maintenance).
9. Documentation for installing the pipelines on a self-managed instance, including how to mirror them there. A hub will use a template by adding a three-line `include:` to its `.gitlab-ci.yml`, copied from the documentation, so hubCI will not need a GitLab counterpart to `use_hub_github_action()`.

#### Hosting and distribution

The GitLab pipelines will be developed and released on GitHub, and GitLab.com will carry a mirror. GitHub will stay the single place for issues, review, versioning and releases. The GitLab templates will sit in the same repository as the GitHub workflows, so a change to one is made and reviewed alongside the other, and the two do not drift apart. GitLab CI can only run on GitLab, so the `hubverse` group on GitLab.com will hold a mirror of the repository. Releases will be mirrored the same way. The group will also hold mirrors of the two CI test hubs that hubverse-actions already tests its GitHub actions against, `ci-testhub-simple` and `ci-testhub-target`. The mirrors will carry across the test hubs' branches, including the fixture branches behind their testing pull requests. Pull requests are not mirrored, so the testing pull requests will be recreated once on GitLab, as merge requests opened from the same fixture branches.

How the mirrors are kept in sync, and how a pull request on GitHub starts the GitLab tests, will depend on the group's GitLab tier. Both will be automated on either tier.

- **With Ultimate.** Pull mirroring, where GitLab fetches from GitHub, and CI/CD for external repositories are Premium and Ultimate features. The GitLab for Open Source programme grants Ultimate to qualifying open source projects at no cost, so the preferred route is to apply to it. CI/CD for external repositories will then mirror hubverse-actions, run the GitLab tests on each push and pull request, and report the result on the pull request. The CI test hubs will be pull mirrors. The cost will be a GitHub token, which has to be renewed before it expires.
- **Without Ultimate.** If the application is not successful, a GitHub workflow in hubverse-actions will push each branch and tag to GitLab.com, start the GitLab tests through the GitLab API on each pull request, and report the result on the pull request. The same push workflow will run in each CI test hub. The cost will be a GitLab access token stored as a GitHub secret, which has to be renewed before it expires.

A hub whose instance can reach the internet will include the templates from the mirror or straight from the GitHub repository. An instance that cannot reach the internet will need its own copy of the repository, and its hubs will include the templates from that copy. Note that on a free-tier instance, such as GitLab Community Edition, that copy will have to be updated by hand or by a scheduled job, because pull mirroring is not available there either. ACEFA's runners can reach the internet, so ACEFA will not need this route. The hubverse still wants to support hubs on instances that cannot. Supporting them will cost little: the GitLab.com mirror will exist anyway, so the only addition is documentation on copying it to an instance.

How the pipelines will get from GitHub to a hub:

```mermaid
flowchart LR
  subgraph gh["GitHub: source of truth"]
    HA["hubverse-actions<br/>GitHub workflows and GitLab pipelines<br/>shared R and bash scripts<br/>issues, review, releases"]
  end
  subgraph glc["GitLab.com: hubverse group"]
    MIR["hubverse-actions<br/>mirror, synced from GitHub"]
    TH["CI test hubs<br/>mirrored fixtures for the pipeline tests"]
  end
  subgraph inst["Institutional GitLab instance"]
    IM["local mirror<br/>(only if the instance cannot reach GitLab.com)"]
    HUB["hub project<br/>.gitlab-ci.yml includes the templates"]
  end
  GHHUB["GitHub hub<br/>uses the workflows as today"]
  HA --> GHHUB
  HA -->|mirror| MIR
  MIR -->|tested against| TH
  MIR -->|include from GitLab.com| HUB
  MIR -->|mirror| IM
  IM -->|include locally| HUB
```

#### Maintenance

Each validation workflow is already a thin GitHub wrapper (`action.yaml`) around R and bash scripts that run validation and build the summary and results comment. The port will add a second wrapper, the GitLab template, around the same scripts. A change to a shared script will then reach both forges in the same release, with no work on the GitLab side.

Once the port exists, a change to a GitHub wrapper will be one of two kinds:

- **A change to what the workflow does**, such as a new input or a new step. The developer who changes the GitHub action will also update the GitLab template, in the same pull request. A check in hubverse-actions CI will fail when a ported action's YAML changes and its GitLab template does not.
- **A change that concerns GitHub only**, such as a Dependabot bump of a marketplace action, `permissions:`, fork handling or the two-stage comment flow. The GitLab template will not change, and a `github-only` label on the pull request will let it pass the check.

Some parts will exist only on GitLab and will be written for it:

- **The results comment.** `mr-comment.sh` will post to the merge request notes API with curl and a project access token. It will take the place of `pr-comment`, `resolve-pr` and the `workflow_run` flow on GitHub. It will post in a single stage, because the pipelines assume submitters are members of the hub project (see Phase 1). It will reuse the shared `summary.R` that builds the comment body today. Only finding the existing note by its marker and creating or editing it will be GitLab-specific.
- **Installing R and packages.** Each job will start from a public R image and keep the installed packages in GitLab's `cache:`. This will take the place of the R setup and dependency caching actions.
- **Tests of the templates.** On each pull request to hubverse-actions, GitLab pipelines will run the templates against the fixture branches of the mirrored CI test hubs, as the `test-validate-*` workflows do for the GitHub actions today. The result will be reported on the pull request, so a broken template is caught before it is merged.

The GitLab side will have few dependencies of its own: a public R image, curl and version 4 of the GitLab API. GitLab has no marketplace actions to keep up to date. Upkeep that does not come from GitHub changes will be small:

- Renewing access tokens before they expire. This covers the token that connects hubverse-actions to GitLab.com (see Hosting and distribution) and each hub's project access token, which the hub's own administrators renew.
- Keeping the templates working as GitLab changes. The tests run on GitLab.com, which runs the latest GitLab version, so a GitLab change that breaks the templates will usually show there before institutional instances upgrade.

**Who will maintain it.** The hubverse team will own the GitLab pipelines as part of hubverse-actions, as it owns the GitHub workflows today. It will make and review the changes, fix breakages, and keep the tests running. Issues and pull requests for both will go to hubverse-actions on GitHub. ACEFA will be requested as a reviewer on changes to the GitLab templates and will take the first look at GitLab-specific issues, such as GitLab behaviour or running on a self-managed instance. Nothing will depend on ACEFA staying involved.

**Expected upkeep.** From December 2024 to September 2025 the validation actions changed eight times. Five were dependency pins, permissions or runner settings, which would have needed no GitLab change. Two were small edits to code comments and to when the workflows run, and one added the target data workflow. From July to November 2026 they changed about thirty times, during a one-off refactor into composite actions that added the results comment. Outside a refactor of that size, we estimate a few changes to the GitLab templates a year. Each will be a small edit, made in the same pull request as its GitHub counterpart. With token renewals, we estimate the GitLab side's upkeep at a few hours a year overall.

#### Alternatives considered

**GitLab.com as the source of truth (rejected).** Develop and release the pipelines in a hubverse group on GitLab.com, where they run, and publish them as CI/CD components in the catalog. The team would then work across two forges, with the GitLab pipelines released out of step with the GitHub workflows they share scripts with. Institutional instances have to mirror a component project wherever it is published, so the catalog gains them nothing. Testing is the one thing GitLab.com would have to provide, and a mirror provides it.

**A prebuilt hubValidations image (deferred).** An image with R, hubValidations and its dependencies installed, rebuilt on each hubValidations release. Jobs on both forges could run in it instead of installing R and restoring the package cache, and GitHub and GitLab runs would then validate with the same package versions. It might also make validation faster, which has not been measured. It would be a new image to maintain, and the port does not need it, because ACEFA's runners can reach a package repository. It is left until validation speed or a hub without internet access calls for it.

**The dashboard on GitLab Pages (deferred).** GitLab Pages has access control, so a GitLab deployment would give a hub a dashboard that only its members can see. The dashboard build tools are container images or a pip package and would run as GitLab jobs as they are. The control room's orchestration would not transfer, because it is GitHub-specific throughout. Where the dashboard workflow and infrastructure are heading is not yet settled, and ACEFA has no near-term need for it, so porting it is left until a hub needs it.

### Visualize the solution

Indicative layout after the port (names illustrative). Everything under `gitlab/` is new:

```
hubverse-actions
  validate-config/
    action.yaml          GitHub wrapper
    validate.R           shared by both wrappers
  validate-submission/
  validate-target-data/
  pr-comment/            github-script
  gitlab/
    validate-config.yml  GitLab pipeline template
    validate-submission.yml
    validate-target-data.yml
    mr-comment.sh        GitLab API via curl

hubValidations
  validate_pr(), validate_target_pr()
    changed files <- git diff against the target branch
```

### Scale and scope

- **Team:** Ruarai Tobin (ACEFA), Anna Krystalli (owner), Matthew Cornell, Nicholas Reich. The split of work is given under Proposed solution.
- **Repos touched:** hubverse-actions, hubValidations; a hubverse group on GitLab.com.
- **Effort:** phase 1 will mostly be translation of a small number of workflows, plus the hubValidations and `validate.R` changes, and is expected to be modest. Phase 2 should be small once phase 1 has settled the layout. Ongoing upkeep is set out under Maintenance.
- **Delivery date:** none set. Phase 1 is driven by ACEFA's need.
