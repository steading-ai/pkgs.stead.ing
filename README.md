# pkgs.stead.ing

The package repository for every [Steading](https://stead.ing/) component, served at [pkgs.stead.ing](https://pkgs.stead.ing). It holds the list of components, the workflows that publish and promote their packages, and the site. Steading's wiki covers how [packages](https://github.com/steading-ai/wiki/blob/main/pages/packages.md) reach you and how [releases](https://github.com/steading-ai/wiki/blob/main/pages/releases.md) are versioned and upgrade unattended.

Fedora is the first distribution it serves. Each component's release builds and attests its own rpms; this repository verifies those attestations, signs the rpms and the repository metadata with the [Steading signing key](docs/signing-key.md), and publishes them to two channels:

- `edge` gets every release as soon as it is published.
- `stable` moves to the newest `edge` build that has been in `edge` for at least 48 hours and hasn't been yanked.

A component's release starts the `publish` workflow itself once it has published, so a release reaches `edge` within minutes. It does so with a token from the `steading-pkgs-dispatch` GitHub App, which is installed on this repository alone with Actions write. `publish` also runs on a 15-minute schedule: that is what promotes a build to `stable`, and it picks up a release whose own start failed.

A maintainer can also run `publish` by hand to promote a build to `stable` before its 48 hours are up, or to yank one from both channels. Either waits for a maintainer's approval in the `approval` environment before anything is signed or published. A run that the App starts may only sync: `publish` refuses a promote or yank that a person didn't start.

## Install

```bash
sudo dnf install https://pkgs.stead.ing/steading-release.noarch.rpm
sudo dnf install skift
```

`steading-release` adds the repository and its signing key. Or add the repository alone, and check the key's fingerprint against the one on [pkgs.stead.ing](https://pkgs.stead.ing) when dnf asks to import it:

```bash
sudo dnf config-manager addrepo --from-repofile=https://pkgs.stead.ing/steading.repo
sudo dnf install skift
```

To follow `edge` instead:

```bash
sudo dnf config-manager setopt steading.enabled=0 steading-edge.enabled=1
```

## Contributing

Steading's [contributing guide](https://github.com/steading-ai/wiki/blob/main/pages/contributing.md) says where to talk, how to send work, how the projects are licensed, and how to report a vulnerability. [AGENTS.md](AGENTS.md) holds this repository's rules and checks.
