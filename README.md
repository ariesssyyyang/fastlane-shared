# fastlane-shared

One set of [fastlane](https://fastlane.tools) lanes for my iOS and macOS apps:
code signing, TestFlight uploads, App Store screenshots and preview videos, and the
"What's New" text.

## Why

I used to copy the lanes from one app to the next. A fix made in one app never
reached the others, and a new app sometimes started from an old copy. Now the lanes
live here, and each app imports them with `import_from_git` every time fastlane runs.

That is a trade-off: a push to `main` changes every app at once, good or bad. For one
developer with several small apps it is worth it, as long as every change is
[tried in an app first](#change-it). A team would rather pin a version.

What the lanes take care of:

- **Certificates are never created by accident.** Apple limits how many an account
  can have, so signing is read-only unless you ask for more.
- **Build numbers start at 1 for every version**, one above the highest on TestFlight.
- **A failed screenshot or text upload does not fail the release.** The build is already out
  by then, so it is only a warning.
- **A mistyped option stops the run**, instead of being ignored.

`beta` also runs on GitHub Actions.
[testflight-bot](https://github.com/ariesssyyyang/testflight-bot) starts it from Slack.

## Use it in an app

`fastlane/Fastfile` holds only what is specific to the app:

```ruby
APP = {
  name: "MyApp",
  bundle_id: "com.example.myapp",
  certificates: "git@github.com:me/certificates.git"
}.freeze

import_from_git(url: ENV["FASTLANE_SHARED"] || "https://github.com/ariesssyyyang/fastlane-shared.git")
```

| Key | Needed | Meaning |
|---|---|---|
| `name` | yes | Name of the `.xcodeproj` and its scheme |
| `bundle_id` | yes | The id that ships. Debug builds use the same id plus `.dev` |
| `certificates` | yes | Your private [match](https://docs.fastlane.tools/actions/match/) repo, branch `main` |
| `platforms` | no | `%w[ios]` (default), `%w[macos]` or `%w[ios macos]` |
| `embedded` | no | Id suffixes shipped inside the app, e.g. `%w[watchkitapp]` |
| `preview_still` | no | Frame shown before a preview video plays, e.g. `"00:00:10:00"`. Without it Apple picks one, around second 5 |

The lanes also expect:

- `team_id("...")` in `fastlane/Appfile`
- an [XcodeGen](https://github.com/yonaskolb/XcodeGen) `project.yml` with the version
  in `settings.base.MARKETING_VERSION`
- manual signing, with the profile names match uses
- an App Store Connect API key in the environment: `ASC_KEY_ID`, `ASC_ISSUER_ID`, and
  either `ASC_KEY_FILEPATH` or, on CI, the base64 key in `ASC_KEY_CONTENT`

Fork it rather than import it: `main` changes whenever my apps need it to.

## Lanes

| Command | What it does |
|---|---|
| `bundle exec fastlane signing` | Install certificates and profiles. `upsert:true` creates missing ones and adds new devices, `regenerate:true` replaces them |
| `bundle exec fastlane next_build` | Say which build number the next upload gets |
| `bundle exec fastlane beta` | Build and upload to TestFlight (iOS). `upload:false` stops after the export, `screenshots:false` and `release_notes:false` leave those alone on the App Store |
| `bundle exec fastlane screenshots` | Upload only the App Store screenshots and videos |
| `bundle exec fastlane release_notes` | Upload only the "What's New" text |
| `bundle exec fastlane register_this_mac` | macOS apps only |

## App Store screenshots and videos

Put them in the app's repo and `beta` uploads them after the build:

```
AppStore/Screenshots/en-US/1-clock.png           shown in name order
AppStore/Previews/en-US/preview-IPHONE_67.mp4    the name must contain the display type
```

- App Store Connect is made to match these folders: what is not here is deleted
  there. A folder that is missing or empty is skipped, and nothing is deleted.
- Only changes are sent.
- A version must be open for editing, not waiting for review, and the language must
  already exist on it. Otherwise they are skipped.
- Videos must be 15 to 30 seconds. `IPHONE_67` is the 6.9" display, 886 x 1920.

## "What's New"

Write it in `fastlane/metadata/<language>/release_notes.txt` and `beta` sends it after
the build. No other App Store text is touched.

- The file wins: a text typed into App Store Connect is replaced when it differs.
- The version open in App Store Connect must be the one in `project.yml`, not waiting
  for review, and the language must already exist on it. Otherwise it is skipped.
- A text that is still the one of the live version is skipped with a reminder, so
  forgetting to write a new one does not publish the old one again.
- Skipped for the first version of an app, which has no "What's New".

## Change it

1. Commit the change here, but do not push.
2. In an app, run against this folder instead of GitHub:
   `FASTLANE_SHARED=<path to this repo> bundle exec fastlane beta upload:false`
3. Push once that works.

## License

[MIT](LICENSE)
