# Bluemax

Personal [Bazzite](https://bazzite.gg/) Deck image (`bluemax-bazzite`) for gaming
and [uCore](https://projectucore.org/) image (`bluemax-ucore`) for homelab servers.

## Installation

Replace `IMAGE` with `bluemax-bazzite` or `bluemax-ucore`, rebooting after each rebase:

```bash
# Install signing keys and policies, then reboot.
rpm-ostree rebase ostree-unverified-registry:ghcr.io/maxexcloo/IMAGE:latest

# Switch to the signed image, then reboot.
rpm-ostree rebase ostree-image-signed:docker://ghcr.io/maxexcloo/IMAGE:latest
```

Verify signatures against `cosign.pub` with [cosign](https://github.com/sigstore/cosign):

```bash
cosign verify --key cosign.pub ghcr.io/maxexcloo/IMAGE
```

## Streaming

`bluemax-bazzite` ships Punktfunk with its user services enabled. Open the
[console to pair devices](https://docs.punktfunk.unom.io/docs/quickstart) and
configure [Game Mode permissions](https://docs.punktfunk.unom.io/docs/gamescope#the-punktfunk-group).
In the client, use a [screen preset](https://docs.punktfunk.unom.io/docs/client-settings#host-screen-in-a-preset)
with **Only screen** for a client-sized session, or select the TV connector to mirror.

## Development

Uses the [shared Mise configuration](https://github.com/maxexcloo/dotfiles#shared-tools--tasks):

```bash
mise run check
```

## Licence

AGPL-3.0 - see [LICENSE](LICENSE).
