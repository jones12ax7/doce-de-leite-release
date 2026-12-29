# Doce de Leite: public releases

Public repository with only the web installer and the release assets of Doce de Leite. The source is in
the private repository `jones12ax7/doce-de-leite` (local folder `../doce-de-leite/`, see its CLAUDE.md,
section Releases); its workflow `release.yml` creates the releases here with a personal token.

- `index.html`: installer page (ESP Web Tools). Edit it here.
- `.github/workflows/pages.yml`: on each release (or by hand, e.g. after editing `index.html`) downloads the `.bin` of the latest
  release, writes `manifest.json` and deploys to Pages: https://jones12ax7.github.io/doce-de-leite-release/
  (Settings › Pages › Source = GitHub Actions).
- Binaries are not committed: they live only as release assets.
- License: `LICENSE` (closed-source freeware, from 1.5 on), `LICENSE.pt.md` and `THIRD_PARTY_NOTICES.txt` are copies
  of the ones in the source repository. `LICENSE-1.4-and-earlier.txt` is the GPL-3.0 of the older releases.
- Pages ignores a second deployment of the same commit, so each release needs a new commit here: the source
  repository's `release.yml` commits `VERSION` before creating the release. To deploy by hand, commit something first.
