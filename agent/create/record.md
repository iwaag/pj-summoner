## record (do)

Write `outcome.md` and attach it: what was made (id, repository, first commit, workspace), the plan
entry and its grounds ("no ground" when made without a braindump; one can be linked later), or the refusal and what would change it; and **how to ask the new project for
work**: `agdev core request freework --workspace <id> --request <file> --author <who>`, or a delegation to
`<id>/freework` from a conversation, or the WFE page `#/ws/<id>`. The node's outcome is that in two
lines; when the requester is a run, that outcome is its result.

## A request from another installation

- **The result is the plan entry** (see `record`): the requesting installation reads it from the
  outcome, not from this host's pages.

For a requester on another installation, `outcome.md` and the node's outcome say instead: the id,
the repository (this installation's Gitea), the first commit, the plan entry with its grounds, and
how the requesting installation asks the new project for work: a delegation to `<id>/freework` with
`instance: <this installation's id>` (`agdev core peer status` / `agdev core cluster advertisement` print the id),
once `agdev core cluster resolve <id>/freework --instance <this installation's id>` is READY (this
installation advertises it within a minute). Do not tell it to use `agdev core request` or this host's WFE
page: those are for people and runs here.
