# AGENTS.md — mpvEx patches (kyurem39/mpvEx-patches)

## Project
Morphe patch bundle for mpvEx (`app.marlboroadvance.mpvex`, target 1.3.1-playstore), built from MorpheApp/morphe-patches-template.
Patches: Vietnamese language (UI translation), Subtitle translation (Google gtx endpoint, dual/replace), Patch info (shared, About text), shared settings panel (Activity "kyurem39's patches" + entry row in mpvEx Advanced & About), Independent audio (audio-focus bypass).
Layout: `patches/src/main/kotlin/` (patches, fingerprints), `patches/src/main/resources/`, `extensions/extension/src/main/java/` (Java runtime: MorphePrefs, MorpheHook, MorpheLocale, MorpheSubtitles, panel). Verify real paths in the file tree before editing; do not trust this list blindly.

## Working style
- Minimal change: targeted edits, no refactors, no new dependencies, no repo-wide scans. Read only the files the task needs.
- Never invent class/method/pref/fingerprint names: confirm in source; mark unknowns [uncertain].
- Unclear requirement: ask ONE question. Needs more than 2 fingerprints or a new technique: STOP and report in at most 6 lines.
- Output: terse. Per step `✅ done` / `❌ step — error — fix`. Diffs only, no file dumps, no restating the task. Reply in Vietnamese if the user writes Vietnamese; code, comments and commits in English.

## Per-feature process
1. Survey (read-only): hooks/fingerprints needed, breakage risk across mpvEx versions. Plan of at most 25 lines. STOP and wait for "approved".
2. Implement, `./gradlew buildAndroid`, `git restore` the generated files, commit with explicit paths. If the user has given an APK path, apply the built `.mpp` to it as documented (patch only, NEVER install) to verify the fingerprints; otherwise state "fingerprints not verified against the APK" in the final report.
3. Push `dev` with the push protocol in the Git rules. CI creates the pre-release from feat:/fix: commits.
4. The user patches mpvEx with the pre-release in Morphe Manager and tests. You provide a test checklist; you never test yourself.
5. A stable release is the user's step (merging the bot PR on the web).
New patch checklist: name and one-line description; `compatibleWith` same as the other patches; `dependsOn` the shared patch like the others; NEVER make another patch depend on the Vietnamese patch; user-controllable behavior gets a panel switch (state the default and polarity: ON = feature active) that is hidden when its patch is not applied; labels in English plus Vietnamese through the panel's existing mechanism; do not edit the README patch table (generated); commit as `feat:`.

## Git rules
- Work on `dev`. Commit prefixes ONLY feat: / fix: / chore: (not docs:). No Co-authored-by trailers. Never `git add -A`: add explicit paths.
- Never commit generated files: CHANGELOG.md, patches-bundle.json, patches-list.json, gradle.properties (version), the README patch table. A build modifies them: `git restore` them after every build.
- `pull.rebase=false`; always `--no-edit`; never open an editor; never rebase, `reset --hard`, drop a stash, force push, move/delete tags, or create manual "chore: Release" commits. History was rewritten once; the template README warns that force-pushing release commits breaks releases.
- Unexpected state (rebase/merge in progress, `UU` files, ahead and behind at once, no common ancestor, stray files): STOP and report. Never improvise a fix.
- `gh` is not installed. The user merges PRs on the web.
- Releases: CI semantic-release. A push to `dev` with feat:/fix: creates a pre-release. A stable release = the user merges the bot PR "Merge branch dev to main" with a merge commit (no squash) on the web. Do NOT merge dev into main by hand (a fast-forward ends on a CI `[skip ci]` commit and the workflow does not run).
- After CI commits to `dev`, run `git pull --no-rebase --no-edit origin dev` before the next push.
- Push protocol for `dev`: (a) `git fetch --tags origin`; branch must be `dev`; no rebase/merge in progress; no `UU` files. Uncommitted changes made in THIS task must be committed first. Any other uncommitted changes belong to the user: never touch, stash, restore, add or commit them; they do NOT block the push (only commits are pushed). (b) If behind: `git pull --no-rebase --no-edit origin dev`; conflicts only in generated files: `git checkout --theirs <file>`, `git add <file>`, `git commit --no-edit`; any other conflict: STOP. (c) Scan `origin/dev..HEAD`: subjects start with feat:/fix:/chore:; no `Co-authored-by` or `copilot` in messages; the diff has no generated files, *.apk, *.mpp, *.jks, *.keystore, .env, local.properties, no conflict markers; else STOP (show file/commit only, never a secret value). (d) plain `git push origin dev`; if rejected STOP, never force. (e) report `git status -sb` and tell the user to check the Actions tab; the CI pre-release commit makes local `dev` behind, so pull before the next push.

## Device (absolute)
Never use adb at all. Never launch or test the app yourself. The user installs and tests the pre-release.

## Secrets
Never write API keys, tokens or keystores into files, commits, logs or chat. Never commit *.apk, *.mpp, *.jks, *.keystore, .env, local.properties.

## Lessons (do not repeat)
- Panel switch handlers: persist with `commit()`, read prefs fresh (no caching), never call MPVLib/player objects, never finish the app. Only the Vietnamese toggle restarts the app; the subtitle and audio toggles must NOT.
- Panel language follows the Vietnamese toggle only, not the device language. The settings Activity is `exported=false` with NO LAUNCHER intent-filter (no second app icon).
- Subtitle translation OFF: select the embedded subtitle (type sub, external=false, prefer `default`, else first) on toggle-off and at every file load; never leave sid/sub-visibility modified. Translated file name: `<hash>-GoogleTranslate.<lang>.<ext>` (language code right before the extension).
- Morphe has no API to add Kotlin preference fields or Compose rows: use extension + hooks. Compose names may not survive R8. A fingerprint that does not match must fail patching: report it, do not guess.
- Patch availability must not leak: without the Vietnamese patch there are no `values-vi` resources and no Vietnamese UI.
- The reference repo hxreborn/morphe-patches is GPL-3.0: learn techniques, never copy code.