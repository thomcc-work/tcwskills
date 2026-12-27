# Deployment and evolution

Use this guide when components can update independently, data survives a code rollback, or work
started by an old version can still finish. First establish [which versions have to work
together](../../coding-judgement/references/code-structure.md#compatibility). A project can update a reader and writer in
[one commit](../../commit-quality/SKILL.md#atomic-commits) and still deploy them hours apart.

## Updating a reader and a writer

Suppose a writer stores durations in seconds. A new writer stores explicitly tagged milliseconds,
but the old reader still interprets the number as seconds. Which combinations actually have to work?

If all reads and writes can stop for the update, the operator can convert the records and replace
both programs while the system is offline. Decide how to recover if conversion stops halfway.
Reinstalling the old reader cannot turn milliseconds back into seconds.

If writes must continue as replicas upgrade, deploy readers that understand both formats first.
Switch writers only when every reader that needs the new records can read them. Reverting a writer
can then be safe while reverting a reader might strand records already written in milliseconds.
Keep the extra format support only as long as deployed programs or stored records still need it.

## Work that outlives an upgrade

Consider a worker holding a lease on an issue. Changing the issue ID can make the issue appear
unclaimed while the worker can still act on its old lease. Check which workers can finish or resume
under old IDs, even when the queue looks empty. Can they finish and release their leases before the
change? If live leases must be translated, preserve who owns each one and which effects already
occurred. Restarting workers alone cannot establish either fact.

## Deciding whether two versions can work together

Describe the guarantee before choosing a version check, schema, fixture digest, or contract test.
For example, a schema can establish the unit of a duration while saying nothing about the order
in which updates are delivered. Determine which differences affect the guarantee and which a
consumer can safely ignore.

If you propose relaxing an exact-version check, examine both mistakes the replacement could make.
What breaks if it admits an incompatible pair? What use would it prevent if it rejects a compatible
pair? Use matched versions or coordinated deployment while the evidence is too weak to distinguish
the cases that matter.
