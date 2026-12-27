# What the release check catches

I use fictional examples to explain work involving customer journeys, privacy, and measurement. The [lead and event example](https://github.com/silvermanjared-web/growth-architecture-os/blob/main/07-data-dictionaries/lead-and-event-checks.md) uses invented identifiers. Here’s how the release tool checks a proposed public copy.

The [Go implementation](internal/gate/gate.go) checks exclusions and approved replacements, scans for private content, and compares file contents, file types, executable flags, and symlinks. The comparison leaves both checkouts intact and redacts private findings.

The first field review reconciled 56 differences. It ended with zero differences under the reviewed policy. A new export still needs a fresh check of its source, exclusions, and intended audience.

[Review the policy example](publication-policy.example.json) · [Run the tests](README.md#verify-the-implementation)
