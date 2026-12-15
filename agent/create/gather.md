## gather (study)

The request and its requester (`agdev core run show <run>`); `agdev core catalog status`; `agdev core catalog cluster
status` (it says when there is no cluster catalog); the braindump named, in full with its review
(`agdev core catalog braindump show <path>` or `agdev core catalog cluster show <path>`); if none was named, look in
both catalogs for one whose words call for this wish. Finding none is normal: the project is then made
with no ground. `agdev core summon status` and `agdev core list`. Write
`inputs.md`.

## A request from another installation

`agdev core run show <run>` says when the request was entrusted by a delegation of a peer (another
installation: `entrustedBy.peer`). Its requester is that run's agent, and `onBehalfOf` names the
person it acts for. Then, here and in the later nodes (each node's guide has its part):

- **The ground** is named in the text as `cluster:braindumps/episodes/<path>/braindump.md`, usually
  with the catalog commit the requester read. Nothing is attached: read it yourself from this
  installation's clone of the cluster's catalog (`agdev core catalog cluster show <path>`). If its head
  differs from the commit named, read the head and say so in `inputs.md`. A ground that is not in
  the cluster's catalog is not a ground: say so in `inputs.md` and go on with no ground (or with the
  grounds that do exist).

A request from this installation (a local requesting agent, a person) is unchanged: everything else in the
node guides applies as written.
