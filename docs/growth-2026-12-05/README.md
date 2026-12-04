# W49 Japanese subtitle change — Speedmeter

Approved scope: change the Japanese subtitle to `自転車・車の速度計測と走行記録`, submit for App Review, and retain a manual release gate.

## Before / after

- Public version: 1.4.1 (18), version ID `c36b58cd-baed-4f3c-99bd-ba750962eadd`.
- Public Japanese subtitle: `リアルタイム速度計測・走行記録`.
- New version: 1.4.2 (19), version ID `ab33fbad-7278-4b7d-bd50-5ff97144365e`.
- New Japanese subtitle: `自転車・車の速度計測と走行記録` (15 characters), saved and read back via ASC API.
- Japanese and English names, descriptions, keywords, promotion text, privacy/support/marketing URLs retained from public version. Only release notes additionally changed to describe the listing update.
- Japanese and English screenshots retained: 12 assets each across three display types; filenames, source checksums and order within each display type match the public version.
- `releaseType=MANUAL` set and read back with the existing release API key. The analytics API key received ASC 409 `ENTITY_ERROR.ATTRIBUTE.INVALID.INVALID_STATE` for this operation; the release key succeeded.

## Source and validation

Started on clean main at `79b4f6c`, fetched origin and confirmed up to date. Local project version was still 1.4.0 (17), despite public ASC 1.4.1 (18). No Swift source changes were made for this request. Since the v1.4.0 commit, tracked application changes are Xcode project upgrade markers and the existing RevenueCat 5.52.0 → 5.91.0 dependency update, plus export configuration. The public 1.4.1 build's exact source SHA is not recorded in this checkout, so binary identity with that build is unverified.

- Signed Release archive: succeeded.
- App Store IPA export: succeeded.
- Existing unit tests: 13 passed, 0 failed (iPhone 18 Pro / iOS Simulator).
- `git diff --check`: passed.
- IPA SHA-256: `153711236d5ef5141af94b2880311326d1f0a853b7944f57a9a8a1f8acaabba3`.
- `validation.json` records archive properties and test case outcomes.
- Full local logs: `/private/tmp/speedmeter-growth-{archive,export,tests,upload-r2}.log`.

## Submission

Uploaded successfully (Delivery UUID `110b32a6-c101-49b5-a692-aa78963ce41c`), then ASC processing reached VALID. fastlane submitted 1.4.2 (19) at 2026-12-05 01:32:24 JST. API readback confirms `WAITING_FOR_REVIEW`, review submission ID `5fcf513c-d251-498d-a88a-dbbf14148429`, `releaseType=MANUAL`, build 19, and the exact new Japanese subtitle. `submitted.json` and `fastlane-submit.log` preserve the result.

Initial submission encountered a newly required `socialMedia` age-rating answer. The app has no social media feature; `socialMedia=false` was saved and read back. Existing advertising=true and all other answers were retained. See `age-rating-social-media.json` and [Apple’s announcement](https://developer.apple.com/news/?id=tlur8uvi).

Browser visual confirmation is pending parent analytics lead Chrome sign-in; API success alone is not visual confirmation. Approval does not publish this manual-release version.

ASC: https://appstoreconnect.apple.com/apps/6756532069/distribution/ios/version/ab33fbad-7278-4b7d-bd50-5ff97144365e

## Measurement

Baseline 28-day First-time download collection and experiment ledger integration are owned by the parent analytics lead and measurement担当. Missing days must remain missing, with no zero fill. Record actual public release date before starting the post-change observation window.
