# Kiosk mode for the pickup counter

_Working notes for a small project. Work in progress. Things move around between releases._

## Where it is at

A full-screen kiosk for the pickup counter that resets itself after every customer and has an operator fallback. The use case I had in mind: counter staff confirm the person collecting a controlled prescription matches the one on file.

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

## What I learned

- Idle reset is what stops the next person seeing the last result. Do not lengthen it carelessly.
- Pin the app with Android's screen pinning or a device-owner policy, or someone will just leave it.
- The operator PIN comes from `local.properties`. It is not a secret worth much, only a speed bump.
- Match the legal requirement first. In many places a face match supports a pharmacist's check and does not replace it.

## Rough edges

- No instrumented tests that need a licence, so the SDK calls are only exercised by hand.
- The UI is deliberately plain.
- Thresholds (0.85 match, 0.60 liveness) are a first guess, not a measurement.

## Next

- [x] Full-screen, keeps the screen on
- [ ] Device-owner lock task mode
- [ ] Attract screen with rotating instructions
- [ ] Remote reset over MQTT
- [ ] Accessibility pass (large text, voice prompts)

## Running it

The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`. Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync. Plug in an arm64 phone and run the `app` configuration. Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## See also

If a face check is only one step in your onboarding (ID scan, liveness, then match), the [idv-agent](https://github.com/faceonlive/idv-agent) repo chains those together on the server side.
