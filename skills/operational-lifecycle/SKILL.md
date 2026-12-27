---
name: operational-lifecycle
description: >-
  Design or review how operators install, run, update, recover, or remove tools and services.
  Includes deployments, reboot behavior, recurring refreshes, independent updates, and runbooks
  where the procedure is still being decided.
---

# Operational lifecycle

Start with something an operator needs to do. Follow it through the next normal use. For example,
an installer can put new files in the right directory while the running application keeps serving
the old version. Which version will the next caller get, and what, if anything, must the operator do?

Keep the investigation as small as the question permits. A question about startup at boot may need
only one service definition. A review or runbook request gives you permission to inspect the system
and describe it. Exercise changes on disposable installations unless the user has authorized the
particular effects on a real one.

## Follow an operation through its next use

Read the commands or service configuration that actually run. Establish who invokes each operation,
with what permissions and inputs, which files or processes it changes, and when it has to run again.
Separate one-time installation from recurring work such as refreshing source data, publishing the
result, and making the new version available to a running process.

For example, suppose a browser reads a published copy of a working database. Fetching more records
changes the working database. Trace how the publisher prepares and selects a replacement, then check
whether the browser sees it immediately or needs a reload. If the application code hasn't changed,
refreshing the data needn't reinstall the application. A batch report generator that opens the
selected database on each run may need no reload at all.

Follow the parts of the operation that matter in the actual environment:

- A running service might not start after a reboot. Check its startup configuration and whether
  its mounts, network routes, and credentials are available under the account that runs it.
- A successful loopback request establishes that a local listener responds. If public access is
  required, follow the request through the actual proxy or tunnel.
- When replacing or removing an installation, identify the resources it owns, the data the operator
  expects to keep, and effects that survive removal, such as a report someone has already received.
- If a change lets someone replace executable code, check what that code can do under the service
  account or in a privileged installation hook. Write access to data may carry different risks.

## Choose how the operator will do the work

Check what the package manager, application, supervisor, or publisher already supports. In the
database example, if the publisher already builds, verifies, and selects the new copy, use that
operation. Keep a separate staging step if someone must review the copy before public release.
When you change the approach, revisit old steps, flags, and path conventions. Keep the ones that
still serve a requirement.

Establish which updates require a rebuild, reinstall, restart, or external configuration change.
Inputs that always change together may share one update command. Describe a completed one-off
migration only if it affects what someone using the current system must do.

For components that can be upgraded separately or state that survives a rollback, see
[deployment and evolution](references/deployment-and-evolution.md). For an interrupted operation,
check [what was already changed and whether retry is safe](../coding-judgement/references/failures-and-recovery.md#partial-failure-and-recovery).
If the operator needs to diagnose a failure, check
[what evidence they can see](../coding-judgement/references/failures-and-recovery.md#diagnosability).
Use [architecture design](../architecture-design/SKILL.md) if the work exposes an unresolved choice
about which component owns an operation or interface.

## Verify the result

Exercise the changed behavior where its consumer can observe it. Repeat the operation or interrupt
it if that exposes a failure a successful first run could hide. Reuse evidence for unchanged steps.
Say which outcome you exercised, such as installing, restarting, recovering, or reaching a service
from outside. A valid configuration file alone establishes none of those.

In the requested explanation, findings, or runbook, tell the operator what to do once, what to repeat,
and how to recognize success or recover. For external configuration, give the entry point, fields,
and values, or link to a procedure that does. Identify any remaining decision or unverified behavior
that changes what the operator can rely on. Use the
[editorial pass](../holistic-writing/references/editorial-pass.md) for substantial prose.
