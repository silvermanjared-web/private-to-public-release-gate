![What should stay private?](assets/cover.svg)

# Private-to-public release gate

A public example should teach someone how the work happens without exposing a private client, a credential, or an internal process. This Go tool compares a proposed export with the version someone has already reviewed.

## What the first review found

The first comparison found **56 differences** across the private source and its public copy. Of those, 25 were content differences, seven appeared only in the public copy, and 24 were private exclusions.

The team recorded a decision for each path. Some files kept a reviewed public version. Others belonged on only one side. The same check then reported zero differences against that policy. That result describes one reconciliation. A reviewer still needs to inspect new content.

## Run a comparison

Copy [the example policy](publication-policy.example.json) into the private repository as `publication-policy.json`. Set the exclusions, approved overrides, synthetic identities, and private terms before running the command.

~~~bash
go run ./cmd/release-gate \
  -source /path/to/private-canonical \
  -distribution /path/to/reviewed-public-checkout \
  -policy /path/to/private-canonical/publication-policy.json \
  -json
~~~

The tool builds the export in a temporary directory and leaves both checkouts alone. Review each finding before approving a release.

## Verify the implementation

With Go installed, run `bash scripts/smoke.sh` and `./scripts/validate.sh`. Inspect [the comparison logic](internal/gate/gate.go) to see how the policy applies. The original consumer is archived.

[What you can verify](proof-points.md) · [Growth Architecture OS](https://github.com/silvermanjared-web/growth-architecture-os) · [Jared Silverman](https://github.com/silvermanjared-web) · [Repository relationships](FEDERATION.md) · [Security](SECURITY.md) · [Usage terms](USAGE.md)
