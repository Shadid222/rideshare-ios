# iOS — Driver identity check

Confirms the driver who starts a rideshare shift. This repo is the iOS version (Swift).

The driver takes a selfie at shift start, matched to the account photo, with liveness on.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Build and run

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## A few caveats

The engine calls are slow enough that they should never run on the main queue.

## Full pipeline

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Lift whatever's useful here into your own project.
