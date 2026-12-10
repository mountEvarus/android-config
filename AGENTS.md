# android-config

Shared build configuration for the owner's Android apps: the version catalog, a Gradle convention
plugin, and the reusable build and release workflow. Apps consume it as a git submodule under
`packages/android-config`. The repo is public.

## Read first

- `README.md`: how an app wires it in, what the plugin sets, and how changes reach the apps.
- `libs.versions.toml`: every version the apps use. Its opening comment explains the toolchain.
- `build-logic/src/main/kotlin/`: the convention plugin. Its comments hold the reasons.
- `.github/workflows/android-app.yml`: the reusable workflow apps call.

## Plans and tickets

Plans, tickets and status live in Notion, under "Personal projects and tickets". This repo's page
is https://app.notion.com/p/41f3d21467878179bfe1d5894c284121. Find the ticket before you start.
There is no changelog in this repo.

## Checks

```sh
cd sample && ./gradlew ktlintCheck lintDebug testDebugUnitTest assembleDebug   # ci.yml
```

Needs JDK 17 and the Android SDK (`README.md`, "Local development").

## Conventions

- Apps call `android-app.yml` at `@main`, so a merge that changes it reaches every app's next
  run at once. The catalog and plugin reach an app only when it bumps its submodule.
- The repo is public and apps clone it with no token, so nothing secret goes here. Keys and
  signing material stay in each app's GitHub secrets.

## Docs

- Docs do not restate config. Name the file instead of copying versions, keys or counts.
- Change a doc in the same commit as the change that makes it wrong. If a Notion page describes
  what you changed, update it in the same session.
- A comment says why, never what.
