# AYAT Video Voice Change - design

## Intent
A phone app for Anas (and anyone he shares it with): pick a video, tap a target
language, get the video back dubbed in that language. A voice sample can be
supplied so the dub uses that voice. Everything runs on the phone; internet is
only used to download models.

## Goals
- Three screens: pick video -> pick language (Bangla, English, Hindi, more) with
  optional voice sample (file or mic) -> Make, with progress and a result to save/share.
- App UI language switchable between Bangla, English and Hindi.
- Branding: name "AYAT", "Dev by Anas", contacts (GitHub sahatanas43000-stack,
  Telegram @Devsahatanas, sahatanas4300@gmail.com) on an About screen, own icon.
- GitHub Actions builds the APK and publishes it to GitHub Releases automatically,
  with no secrets needed.

## Non-goals
- No server or computer pairing, no cloud calls, no accounts.
- No desktop, iOS, Docker or store releases from this repo.

## Anti-goals
- A trimmed app that no longer dubs correctly. The existing on-device dub
  pipeline must stay intact.

## Constraints
- Base: existing native app in `mobile/android` (Kotlin/Compose, minSdk 29).
- License: upstream is AGPL-3.0; LICENSE files and notices stay, source stays public.
- Repo CLAUDE.md: commits carry only the user's git identity, no agent trailers.
- First run downloads several GB of models; slow phones will be slow. Say so in the UI.

## Approaches
1. Slim the existing Android app to the dub flow, rebrand, add UI languages (chosen, my call).
2. Write a new app from scratch reusing only the local engine modules. More work, more risk of breaking dubbing.
3. Keep the full app and only rename. Cheapest, but the user asked for a simple three-step app.

## Decisions
- Dubbing is fully on-phone (user decision).
- UI languages Bangla/English/Hindi, selectable (user decision).
- Release workflow: new `android-apk-release.yml`; builds a release APK on push to
  main and tags, signed with a keystore stored as repo secrets when present,
  otherwise the debug key (my call). Other upstream workflows disabled (my call).
- Application id changes to a new one for AYAT (my call).

## Left to the builder
Exact screen layout, which languages beyond the three, how much of the full app's
tabs to hide versus remove, icon artwork.
