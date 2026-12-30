# fastlane-shared

The only copy of the signing, TestFlight, App Store image and release note lanes. Apps import it
from `main` at run time, so a push here changes every app at once.

- Read `README.md` first; it lists the options, lanes and how to try a change.
- Never push a change that has not passed `beta upload:false` in at least one app,
  run with `FASTLANE_SHARED=<this folder>`.
- A rule that holds for all apps belongs here, never in one app's Fastfile.
- Keep new `APP` keys optional, so apps that do not set them keep working.
- No secrets in this repo: they come from the environment.
- Run fastlane as `zsh -ic 'bundle exec fastlane ...'`: the ASC variables live in
  `~/.zshrc`.
