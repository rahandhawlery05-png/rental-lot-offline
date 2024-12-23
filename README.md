# Car rental handover (Android, Kotlin)

Works with no signal at the handover desk and syncs decision results to your server whenever a connection appears.

Early and small. The flow works end to end in the sample, but expect rough edges.

## Run it

1. Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
2. Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
3. Sync Gradle in Android Studio (JDK 17).
4. Plug in an arm64 phone and run the `app` configuration.
5. Identify a photo with airplane mode on, then turn it off and watch the queue drain.

## Before you use this for real

- [ ] Get consent and write down how long you keep each driver's face
- [ ] Measure the threshold on your own devices and lighting (the numbers here are a first guess)
- [ ] Provide a path for people the camera fails; a face check should never be the only way in
- [ ] Remove `allowBackup`-style leaks: check where the gallery and logs end up on the device
- [ ] Re-test after every SDK update, and pin the aar version you ship
- [ ] Sunglasses on the forecourt are a classic failure. Ask people to take them off before the capture, not after the miss.

## Credits

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

Part of a bigger verification flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).
