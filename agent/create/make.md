## make (do)

```sh
agdev core summon create <id> --name "<name>" --intent "<intent>" --goal "<goal>"… \
  [--because <ground>]… [--subrepo study|wedo|<path>[="<what goes there>"]]… \
  --author "<requester>" --note "<one line: whose wish, which run>"
```

With no ground, leave out `--because`: the entry is `because: []`. The `--note` then also says where
the wish was said (e.g. "the person's words in conversation <id> #<message>, no braindump yet").

Keep the output in `create.txt` and attach it. A refusal is reported as it is. If the project was
made but the entry was refused, fix what the message says and use `--entry-only`. After a
refusal of the wish: complete `No change: refused, <why>`.

## A request from another installation

- **`--author`** of `agdev core summon create` is the person in `onBehalfOf`, not the requester's agent
  (the agent is not the person whose wish it is). **`--note`** names the requesting installation and
  run: "asked by <installation>'s <requesting agent> run <run id> for <person>".
