# Building and deploying the dependency updates

The source build requires Go 1.22.7 or later, as specified in `go.mod`.
This update uses CometBFT v0.37.18 and ibc-go/v7 v7.10.0.
The ICA host keeper is connected to the application query router before its services are registered.

## Chain upgrade

The ibc-go versions between v7.4.0 and v7.10.0 include state-machine changes.
Schedule a coordinated chain upgrade and add the release-specific upgrade handler before validators deploy this binary.
The upgrade plan name and height must be chosen for the release.
A successful fresh single-validator test does not establish compatibility with existing production chain state.

The wasmd v0.45 and wasmvm v1.5 dependency lines remain unchanged.
Moving to a maintained CosmWasm line requires a separate migration.
