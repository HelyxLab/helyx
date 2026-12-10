# HelyxLab

**Independent Technology & Research**

HelyxLab builds tools for understanding complex systems, conducts independent research, and explores software, data visualization, and decentralized infrastructure. **Helyx** remains the validator brand on Genesis L1 and BitSong.

[Institutional website](https://helyx.helyxlab.workers.dev/)

## What this repository contains

A static institutional website written in HTML and CSS. It lists HelyxLab initiatives and links to the separate projects. It does not contain their source code or any validator operations, credentials, infrastructure configuration, or wallet software.

| Project | Focus |
| --- | --- |
| [Phaseflow](https://phaseflow.helyxlab.workers.dev/) | Consensus observation, replay, and historical investigation |
| [Genesis Ocean](https://genesisocean.helyxlab.workers.dev/) | Visual exploration of the Genesis L1 ecosystem |
| [Helyx Names](https://helyxnames.helyxlab.workers.dev/) | Human-readable `.gl1` names on Genesis L1 |
| [Bitcoin Cycle Monitor](https://bitcoin.helyxlab.workers.dev/) | Experimental market observatory for research and education |

## Local development

No build step, backend, package dependencies, or account is required. Run `python3 -m http.server 8080 --bind 127.0.0.1` from a local copy and open `http://127.0.0.1:8080/`. This preview does not emulate Cloudflare's `_redirects` handling.

Production uses Cloudflare Workers Static Assets. Stage only the reviewed static site files, not the checkout or `.git`. Keep the existing domain and URL handling. The exact-path rule in `_redirects` serves the official Google Search Console file without changing other routes.

## License and brand assets

The first-party HTML, CSS, static configuration and repository documentation are available under the [MIT License](LICENSE). The Helyx and HelyxLab names and marks, `assets/helyx-avatar.svg`, the social-preview artwork under `assets/social/`, product imagery, and third-party material are not granted under that license. Separate projects retain their own licensing. Reuse of the code does not imply endorsement or permission to use any brand assets.

See [Asset Rights](ASSET_RIGHTS.md) for provenance and terms of reuse.
