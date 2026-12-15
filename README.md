# summoner

summoner is a project for an [agdev](https://github.com/iwaag/agdev) installation. It answers one
question: **"I want to do this; which projects should my installation have?"**

You write what you want as a **braindump**. summoner reads it with the installation's other
braindumps and its current **summonplan**, looks at the **catalogs** of projects that people share,
and proposes a plan: which projects would arrive, the sentences of yours that call for each, whose
code they are, which of the core's roles they fill, and what no catalog covers. You agree, ask for
changes, or decline. Only after you agree does it add your braindump to your catalog, write the plan and
run `agdev core summon apply`.

This repository is the project as an agdev installation takes it in: a `project.yaml`, the agent's
guides and the workflow definitions. It is not a program you run by itself. It needs an installation
of the agdev core ([`install/`](https://github.com/iwaag/agdev/tree/main/install)); the
core is what runs the workflows and holds your catalog. The formats and commands are the core's:
[`mycatalog.md`](https://github.com/iwaag/agdev/blob/main/core/docs/mycatalog.md) (the
catalog: braindumps, reviews, summonplans, shared projects, roles, `agdev core catalog`) and
[`summon.md`](https://github.com/iwaag/agdev/blob/main/core/docs/summon.md)
(`agdev core summon apply`).

## Getting it

1. **A new installation receives summoner first.** After the core is up, `agdevctl bootstrap-projects`
   without `--plan`, on an installation that names no plan yet, applies the core's reference summonplan,
   [`install/bootstrap/summonplan.yaml`](https://github.com/iwaag/agdev/blob/main/install/bootstrap/summonplan.yaml)
   (written as the plan of the installation, named after its slug). That plan names this repository at
   one commit; summoner fills no role. The core's
   [`docs/install.md`](https://github.com/iwaag/agdev/blob/main/docs/install.md) (Setup) gives the
   order: `bootstrap-projects`, write a braindump, request `summoner/propose`.
2. **Any installation can also put summoner in its own plan**, with this repository as its `source`
   and a commit of this repository as its `commit`, like any project. Use `agdev core catalog plan put` and
   `agdev core summon apply`, or `agdevctl bootstrap-projects --plan <file>` (see
   [`summon.md`](https://github.com/iwaag/agdev/blob/main/core/docs/summon.md),
   "Bootstrap").

## Asking for a proposal

Write your wish in your own words, one file, for example "reproduce iwaag's development style and
start developing". Request a run of the workflow **`propose`** with it as the request:

- the WFE page → project **summoner** → *Request a run* → `propose`; or
- `agdev core request propose --workspace summoner --author <you> --request <file>`
  (`--braindump <file>` on a core older than 2026-11-15).

## What happens, and how to answer

1. **Gather.** It reads your request, your catalog (every braindump and its review, the plan in use), what the
   installation already has, and the catalogs your wish points at, each pinned to the commit it
   read. A catalog is a repository `<user>/mycatalog`; its file `projects.yaml` lists the projects that user shares. A request that
   names a person ("iwaag's ...") points at that person's catalog; a request that names none and
   asks for projects uses the one catalog summoner knows,
   [`iwaag/mycatalog`](https://github.com/iwaag/mycatalog) (iwaag, who develops agdev), and says so.
   Naming a GitHub user is enough to start: `agdev core summon style <user>` (or *Import a development
   style* on the Catalog page) requests this workflow with the wish to reproduce that user's style and
   the catalog's commit.
2. **Propose.** It writes `proposal.md` (what you asked, what you have, each addition with your
   quoted sentences, whose code, roles filled and still empty, what is uncovered) and
   `proposal.yaml` (the complete summonplan) in the run folder.
3. **Ask.** When the proposal would write anything, the run asks you on its question. Answer
   **agree**, **change ...** (say what; you get a revised proposal) or **decline** (nothing is
   written).
4. **Apply**, only after you agree to the exact proposal you were shown: it adds your braindump if one
   was offered, puts the plan in your catalog and runs `agdev core summon apply`. `outcome.md` says what the
   installation has afterwards.

A proposal that adds nothing is a valid result; it says why.

## Keeping the catalog honest: reviews and the index

summoner also owns the upkeep of your catalog, because it is the one project every installation has
and it already reads your braindumps.

- **`review`** writes or refreshes `review.md` beside a braindump: what the braindump asks, what
  exists now and where, what is not real, what was not checked. Request it for one braindump or for
  all that need one: *Ask for a review* on the Catalog page, or
  `agdev core catalog review request [<path>] --author <you>`.
- **`index`** rewrites `challenges.md`, the index of what is not yet real: braindumps that were not
  carried out and challenges (problems found during work) that are not resolved, one or two lines
  each. *Refresh the index* on the Catalog page, or `agdev core catalog index request --author <you>`.

Both write as `summoner-agent` (the Git author), say which catalog commit they read, and do not ask
before writing: they are a signed reading that you can correct. Neither edits a braindump or changes
a challenge.

## What it does not do

- It never removes a project from the plan; it may suggest it.
- It does not create projects that no catalog has: it says the wish is uncovered.
- It changes the installation only with `agdev core catalog` and `agdev core summon`, and only after you agree.
- It adds nothing that no sentence of yours calls for.
- It does not restart services, and none needs it: the observer takes the recovery role from
  `roles.json` by itself.
- It trusts the catalogs it reads only as far as you do: an added project is someone else's code that
  your installation will run. The proposal says whose.

## Files

- [`project.yaml`](project.yaml): the project definition.
- [`agent/guide.md`](agent/guide.md): the agent's rules and the catalog convention.
- [`agent/propose.md`](agent/propose.md): the procedure of `propose`.
- [`agent/upkeep.md`](agent/upkeep.md): the procedure of `review` and `index`.
- [`devdocs/workflows/review.yaml`](devdocs/workflows/review.yaml), [`index.yaml`](devdocs/workflows/index.yaml): the upkeep workflows.
- [`devdocs/workflows/propose.yaml`](devdocs/workflows/propose.yaml): the workflow you request;
  `freework.yaml` is a general conversation workflow.
- [`PROVENANCE.md`](PROVENANCE.md): how this repository relates to its development history.

License: CC0 1.0 Universal ([`LICENSE`](LICENSE)).
