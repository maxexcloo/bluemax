# AGENTS.md

- Keep `cosign.pub` at the repository root (required by BlueBuild).
- Preserve recipe `name` fields (`bluemax-bazzite`, `bluemax-ucore`); they are published GHCR image names used by hosts and Homelab.
- Run `mise run check` locally; verify image builds through the Build workflow (pull requests and branch dispatches build without publishing).
