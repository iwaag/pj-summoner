# The create workflow

Each node's own guide is given when the node starts (`agdev core run start`); the notes this guide names are read when their situation arises.

A `create` run makes one project that exists nowhere yet, for a wish. One request: the wish (the
requester's words) and, if there is one, the braindump it comes from (a path in this catalog or the
cluster's; a cited braindump arrives as an attachment). Sub-repositories the wish names (study/wedo knowledge
repositories, or others) are made with it by `--subrepo`.

**A braindump is not required.** People make projects on a whim and write the braindump afterwards,
or never. A wish with no braindump behind it is made all the same, with no ground (`because: []`,
shown as "no ground"); the person's words and where they said them go in the entry's `--note`. Do
not refuse for want of a braindump, do not ask the person to write one first, and do not stretch an
unrelated braindump into a ground. A braindump can be linked to the project later, like to any
project.

Work in the nodes: **your first action is `agdev core run start <run> gather`**; start each node when you
begin it, attach its artifact (`agdev core run attach <run> <file> --node <node> --title …`), complete it
with a short concrete outcome. Run folder: `devdocs/runs/create/<run-id>/`.
