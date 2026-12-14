---
name: asc-submit
description: Submit or resubmit an iOS or macOS app version together with its In-App Purchases and subscriptions to App Store Connect for review, avoiding the common failure modes (Guideline 2.1(b) IAP completeness rejections, IMAGE_INCORRECT_DIMENSIONS on review screenshots, MISSING_METADATA products, stuck rejected submissions, missing subscription group versions). Use when the user wants to submit an app to App Review, attach IAPs or subscriptions, upload IAP review screenshots, or fix an App Store rejection.
---

# asc-submit: deterministic App Store Connect submission

A step-by-step runbook for the App Store Connect (ASC) API. Follow the steps in
order; each one exists because skipping it causes a rejection or a stuck asset.

API reference: https://developer.apple.com/documentation/appstoreconnectapi

## 0. Auth

Create an API key in App Store Connect (Users and Access > Integrations) and
export it. Never print the key or commit the `.p8` file.

```bash
export ASC_KEY_ID="<key id>"
export ASC_ISSUER_ID="<issuer id>"
export ASC_KEY_PATH="$HOME/.appstoreconnect/private_keys/AuthKey_${ASC_KEY_ID}.p8"
```

Every request needs a short-lived ES256 JWT (`iss` = issuer id, `kid` = key id,
`aud` = `appstoreconnect-v1`, lifetime at most 20 minutes):

```python
import os, time, jwt  # pip install pyjwt cryptography
key = open(os.environ["ASC_KEY_PATH"]).read()
now = int(time.time())
print(jwt.encode({"iss": os.environ["ASC_ISSUER_ID"], "iat": now, "exp": now + 1200,
                  "aud": "appstoreconnect-v1"}, key, algorithm="ES256",
                 headers={"kid": os.environ["ASC_KEY_ID"]}))
```

```bash
export ASC_TOKEN="$(python3 make_token.py)"
asc() { curl -sS -H "Authorization: Bearer $ASC_TOKEN" -H "Content-Type: application/json" "$@"; }
API=https://api.appstoreconnect.apple.com
```

## 1. Upload a new binary

Apple almost always requires a new build on resubmission. Bump the build number
(a version bump alone is enough when the code did not change), then archive and
upload:

```bash
# iOS (Xcode project)
xcodebuild -scheme "<scheme>" -configuration Release -archivePath build/App.xcarchive archive
xcodebuild -exportArchive -archivePath build/App.xcarchive -exportPath build -exportOptionsPlist ExportOptions.plist
xcrun altool --upload-app --type ios --file build/App.ipa --apiKey "$ASC_KEY_ID" --apiIssuer "$ASC_ISSUER_ID"

# Flutter: `flutter build ipa --build-number <N>`, then upload the .ipa the same way.
# macOS: upload the signed .pkg with `--type macos`.
```

`altool` looks for the key in `~/.appstoreconnect/private_keys/`.

Poll the build until `processingState` is `VALID` before attaching it:

```bash
asc "$API/v1/builds?filter[app]=<app id>&filter[version]=<build number>&fields[builds]=processingState"
```

## 2. Version prerequisites

- **Export compliance.** Set `usesNonExemptEncryption` on the build, or attaching
  the version later fails with 409 `ENTITY_ERROR.ATTRIBUTE.REQUIRED`:
  ```bash
  asc -X PATCH "$API/v1/builds/<build id>" -d '{"data":{"type":"builds","id":"<build id>","attributes":{"usesNonExemptEncryption":false}}}'
  ```
- **What's New.** `whatsNew` must be filled on **every** localization of the
  version, not only the primary one. One missing locale blocks submission.
- **Attach the build** to the editable `appStoreVersion`:
  ```bash
  asc -X PATCH "$API/v1/appStoreVersions/<version id>/relationships/build" -d '{"data":{"type":"builds","id":"<build id>"}}'
  ```

## 3. The 2.1(b) trap: IAP completeness

Before submitting, **every** In-App Purchase and subscription the app defines must
be either in the review submission **or** already `WAITING_FOR_REVIEW` /
`READY_FOR_SALE`. A single product left in `READY_TO_SUBMIT` or
`MISSING_METADATA` and not attached leads to a Guideline 2.1(b) App Completeness
rejection ("In-App Purchase products have not been submitted").

Never hand-build a partial cart. Enumerate all products first and stop if any is
not submittable:

```bash
asc "$API/v1/apps/<app id>/inAppPurchasesV2?limit=200&fields[inAppPurchases]=productId,state"
asc "$API/v1/apps/<app id>/subscriptionGroups?include=subscriptions&limit=200"
```

If any product is `MISSING_METADATA`, fix it with section 4 or 5 first.

## 4. Why an IAP is MISSING_METADATA

A consumable or non-consumable needs **all** of:

1. A localization with `name` (max 30 characters) and `description` (max 45).
2. A price schedule.
3. **Availability.** Without it the product stays `MISSING_METADATA` even when
   localization, price and screenshot are set:
   ```bash
   asc -X POST "$API/v1/inAppPurchaseAvailabilities" -d '{"data":{"type":"inAppPurchaseAvailabilities",
     "attributes":{"availableInNewTerritories":true},
     "relationships":{"inAppPurchase":{"data":{"type":"inAppPurchases","id":"<iap id>"}},
       "availableTerritories":{"data":[{"type":"territories","id":"USA"},{"type":"territories","id":"DEU"}]}}}}'
   ```
   List all territory ids with `GET /v1/territories?limit=200` (paginate) and pass
   the full list.
4. A review screenshot (section 6).

## 5. Subscriptions: extra requirements

Everything from section 4, plus:

1. Localization with `name` **and** `description`. A missing description means
   `MISSING_METADATA`.
2. A price in **every** territory, not just the United States. Read the price
   points for your base price
   (`GET /v1/subscriptions/<id>/pricePoints?filter[territory]=USA`), fetch the
   equalized points for that price point (`GET /v1/subscriptionPricePoints/<id>/equalizations`)
   and create a `subscriptionPrices` entry per territory.
3. Availability: `POST /v1/subscriptionAvailabilities` with all territories, same
   shape as section 4.3 with relationship `subscription`.
4. A localization on the subscription group itself.
5. **Group version in the submission.** For the first subscription in a group
   that was never approved, the review submission must also contain the
   `subscriptionGroupVersion` item, or submitting fails with 409
   `SUBSCRIPTION_SUBMISSION_REQUIRES_GROUP_VERSION`.
6. A review screenshot (section 6).

## 6. Review screenshot is not the promo image

There are two different image slots with different size rules:

| Slot | Endpoint | Size |
|---|---|---|
| Review screenshot (for the reviewer) | `POST /v1/inAppPurchaseAppStoreReviewScreenshots`, `POST /v1/subscriptionAppStoreReviewScreenshots` | App screenshot size, e.g. iPhone 1290x2796, Mac 1280x800 |
| Promotional image (shown on the store) | `POST /v1/inAppPurchaseImages`, `POST /v1/subscriptionImages` | 1024x1024 |

Posting a screenshot to the promotional slot fails asynchronously with
`IMAGE_INCORRECT_DIMENSIONS` even though the image size is right for a
screenshot. **If you see that error on a correctly sized screenshot, switch to the
review screenshot endpoint instead of trying other sizes.** Delete any image you
created in the wrong slot.

Upload flow for the review screenshot (flat RGB PNG, no alpha channel; headless
browser captures usually carry alpha, so flatten them first):

1. Reserve: `POST` the endpoint with `fileName`, `fileSize` and the product
   relationship.
2. Upload the bytes with each `uploadOperations` entry from the response
   (`PUT` to its `url` with its `requestHeaders`, byte range `offset`/`length`).
3. Commit: `PATCH` the screenshot with `{"uploaded":true,"sourceFileChecksum":"<md5>"}`.
4. Poll `assetDeliveryState.state` until `COMPLETE`.

## 7. Create the submission and submit

1. **Cancel a stuck submission.** A rejected submission in state
   `UNRESOLVED_ISSUES` for **the same app version** blocks a new one ("Version is
   not ready to be submitted yet"). Only cancel a submission that contains the
   version you are submitting:
   ```bash
   asc "$API/v1/apps/<app id>/reviewSubmissions?filter[state]=UNRESOLVED_ISSUES&include=items"
   asc -X PATCH "$API/v1/reviewSubmissions/<id>" -d '{"data":{"type":"reviewSubmissions","id":"<id>","attributes":{"canceled":true}}}'
   ```
2. **Create** a review submission (`"platform":"IOS"` or `"MAC_OS"`):
   ```bash
   asc -X POST "$API/v1/reviewSubmissions" -d '{"data":{"type":"reviewSubmissions","attributes":{"platform":"IOS"},
     "relationships":{"app":{"data":{"type":"apps","id":"<app id>"}}}}}'
   ```
3. **Add items** with `POST /v1/reviewSubmissionItems`, one per object. The
   relationship key must match the object:

   | Object | Relationship key |
   |---|---|
   | App version | `appStoreVersion` |
   | In-App Purchase | `inAppPurchaseVersion` |
   | Subscription | `subscriptionVersion` |
   | Subscription group | `subscriptionGroupVersion` |

   Using `inAppPurchase` or `subscription` directly fails with
   `RELATIONSHIP.UNKNOWN`. Check every item response; stop on the first error.
4. **Verify the cart**: read back the items and confirm every product from
   section 3 is either in the cart or already in review / on sale.
5. **Submit**:
   ```bash
   asc -X PATCH "$API/v1/reviewSubmissions/<id>" -d '{"data":{"type":"reviewSubmissions","id":"<id>","attributes":{"submitted":true}}}'
   ```
6. **Confirm** that the app version, every IAP and subscription, and the review
   submission are all `WAITING_FOR_REVIEW`. If submitting returns 409, read
   `meta.associatedErrors`; it names the missing piece (group version, price,
   availability).

## Gotchas index

| Symptom | Cause | Section |
|---|---|---|
| 2.1(b) rejection | An IAP was not in the submission | 3 |
| `IMAGE_INCORRECT_DIMENSIONS` | Wrong slot (promo vs review), not the size | 6 |
| IAP `MISSING_METADATA` | Availability not created | 4.3 |
| Subscription `MISSING_METADATA` | US-only price or no description | 5.1, 5.2 |
| 409 `SUBSCRIPTION_SUBMISSION_REQUIRES_GROUP_VERSION` | Group version item missing | 5.5 |
| "Version is not ready to be submitted yet" | Stuck `UNRESOLVED_ISSUES` submission | 7.1 |
| `RELATIONSHIP.UNKNOWN` on an item | Wrong relationship key | 7.3 |
| 409 on attaching the version | `usesNonExemptEncryption` not set | 2 |
