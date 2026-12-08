# Security

Yori lets people run commands on each other's machines, so a security
problem in it matters. Report one privately, so it stays private until it
is fixed.

## Reporting a problem

Use GitHub's private vulnerability reporting: on the repository the
problem is in, open the **Security** tab and choose **Report a
vulnerability**. Only you and the project's maintainers see the report.
Not sure which repository? Choose the closest, and say in the report what
else it reaches.

Never report one in a public issue, pull request or discussion.

## What to include

- What someone could do that they shouldn't: see, type into or end a
  terminal they weren't given, take a role or a machine's place that isn't
  theirs, read or change what a relay passes, or install a build that
  isn't a signed release.
- The version of each Yori program involved (each says it with
  `--version`), and the systems they ran on.
- The steps that show it, as small as you can make them, and what you saw.

## What happens next

The report is answered in its own thread, where the fix is worked out
with you. The fix ships in a release, and the report becomes a published
advisory once that release is out, crediting you if you want to be
credited.
