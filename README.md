# Enrol and identify for the agent counter

_Working notes for a small project. Early and small. The flow works end to end in the sample, but expect rough edges._

## Where it is at

Keeps a small on-device gallery of customers: enrol someone once, then ask who is this for any photo. The use case I had in mind: a village banking agent confirms a customer on the handset before paying out cash.

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

## What I learned

- Ids are never reused, so do not assume a deleted record's id will come back.
- `identify` can return several candidates. Only the best one above your limit counts as a match.
- Enrol under the same conditions you will identify in, or scores drop.
- Agents are not security staff. Keep the screen to two outcomes and a clear next step for each.

## Rough edges

- No instrumented tests that need a licence, so the SDK calls are only exercised by hand.
- The UI is deliberately plain.
- Thresholds (0.82 match, 0.55 liveness) are a first guess, not a measurement.

## Next

- [x] Enrol and identify entirely on the device
- [ ] Edit name and note in place
- [ ] Search and page through the gallery
- [ ] Bulk import from a folder of photos
- [ ] Show the top three candidates, not only the best

## Running it

- [ ] Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
- [ ] Plug in an arm64 phone and run the `app` configuration.
- [ ] Enrol one person from a photo, then use *Who is this?* with a different photo of them.

## See also

Need the document step as well? See [idv-agent](https://github.com/faceonlive/idv-agent), an identity-verification agent from FaceOnLive that runs document, liveness and face match as one flow.
