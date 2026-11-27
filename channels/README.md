# NISKALA signed update channel

This public repository distributes release packages only. No account credentials, private signing keys, workspace or journal data belong here.

## Beta / release candidate channel

The Windows v2.5.0 RC client reads `channels/beta.json` over HTTPS. Until a publisher enrolls a public Ed25519 key in the client and publishes a signed manifest, no online installation is offered. A missing feed is not an update.

Publish an update as follows:

1. Build `NISKALA-Update-X.Y.Z.zip` in the legacy two-entry package format (`manifest.json` and `NISKALA-App.exe`). Test the package and record its SHA-256 from a trusted build.
2. Run the local NISKALA Publisher utility with the package and confirm its independently obtained SHA-256. The publisher creates `beta.json` using a locally held Ed25519 private key. Never upload or share that private key.
3. Publish the ZIP as an asset of GitHub Release tag `vX.Y.Z` (asset name must be exact). Include the applicable open-source notices and corresponding source where required by licenses.
4. Verify that the release asset is downloadable. Only then add or replace `channels/beta.json` on main with the signed manifest from step 2. Never edit the signed payload or signature by hand.

The client verifies the manifest signature, version, platform, channel, ZIP size and SHA-256 before staging. User approval is required. No token is required for public downloads. A stable channel is reserved for a later release; do not advertise this RC as stable.
