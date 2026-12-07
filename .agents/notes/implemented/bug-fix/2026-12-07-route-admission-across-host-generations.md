# Agent Note: the route guard follows the host, not one fixed API

Status: implemented

## Problem

DSH 0.2.3 moved the browser-trust fence. The carrier now resolves a route's `auth` policy
before dispatch and hands the handler the admitted `Peer`; 0.2.2 has no such step, so every
plugin route there must ask `connection.admit` itself. The guard was written for 0.2.2 and
called `admit` unconditionally.

On 0.2.3 that call throws: `cannot get property "connection.authentication" without inject`.
`admit` reads an injected sub-service from the plugin context, and this plugin never declared
it. The guard caught the throw and answered 403, so on the alpha.4 evaluation the panel loaded
but every route answered 「没法确认请求来自哪里」 and the library was empty. The failure is a
regression on the host line, but the fix is ours: a guard that has to work on both generations.

## Decision

Every guarded route declares `auth: 'required'`, and the guard reads its third handler
argument as the host's decision: a `Peer` there means the carrier already verified `Host`,
`Origin` and the session cookie, and the handler runs without asking anything. With no
argument — 0.2.2 and earlier — the old `connection.admit` path runs unchanged and stays closed
by default: no connection service, a malformed one, a throw, or a rejection all refuse.

The argument is a contract, not a version string: the newer carrier never passes a `Peer` to a
route it refused, and it passes one for every `required` route it dispatched.

## Alternatives considered

- **Drop the guard and rely on route-level `auth` alone.** Removes a whole code path, and opens
  every route on 0.2.2, which has no route-level admission at all — the deployment this plugin
  is running on today.
- **Inject `connection.authentication` and authenticate in the handler.** Works on 0.2.3, but
  needs a second, differently shaped check for 0.2.2, and re-verifies a cookie the carrier
  already checked. Two sources of truth for one decision.
- **Read the host version from the runtime manifests.** Needs packages this repository does not
  depend on, and breaks when the version string moves. The handler argument is observable
  behaviour rather than a name we would be guessing at.

## Consequences

The guard has two paths, and both are tested: the route tests mount the plugin on a fake
carrier whose `admit` throws exactly the 0.2.3 error, and the unit tests pin that a `Peer`
short-circuits the check and that a guarded route declares `auth: 'required'`. A third carrier
generation would need a new signal; until one exists the rule is: the carrier's decision wins
when it gives one, ours when it does not.
