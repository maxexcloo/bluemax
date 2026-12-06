# AGENTS.md

## Structure

- Keep `cosign.pub` at the repository root as required by BlueBuild.
- `files/<recipe>/` ships in that recipe; `files/dnf/` holds repo files for the
  `dnf` module.
- Recipe filenames describe source organisation; their `name` fields are published
  image identities. Preserve those names unless migrating their consumers.
- Cloudflared's RPM scripts need `/var/usrlocal/bin` created before installation
  because Atomic images symlink `/usr/local` there.

## Verification

- Run `mise run check`, and `bluebuild validate` on each changed
  `recipes/*.yaml`, then confirm the CI image builds.
