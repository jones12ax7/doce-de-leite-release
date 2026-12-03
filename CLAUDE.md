# Doce de Leite: public releases

Public repository with only the web installer and the release assets of Doce de Leite. The source is in
the private repository `jones12ax7/doce-de-leite` (local folder `../doce-de-leite/`, see its CLAUDE.md,
section Releases); its workflow `release.yml` creates the releases here with a personal token.

- `index.html`: installer page (ESP Web Tools). Edit it here.
- `.github/workflows/pages.yml`: on each release (or by hand, e.g. after editing `index.html`) downloads the `.bin` of the latest
  release, writes `manifest.json` and deploys to Pages: https://jones12ax7.github.io/doce-de-leite-release/
  (Settings › Pages › Source = GitHub Actions).
- Binaries are not committed: they live only as release assets.
