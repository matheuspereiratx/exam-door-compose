# exam-door-compose

![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84) ![on-device](https://img.shields.io/badge/inference-on--device-orange)

## What's new

**0.1.0** — first cut

- Jetpack Compose UI
- Single ViewModel holding one state
- Photo picker input
- State you can unit test

**Unreleased** — planned

- Navigation to a history screen
- Dark theme tuned for the exam hall door
- Animated result states
- Screenshot tests

## About

A small Compose app that walks a candidate through pick, check and result, with the state held in one ViewModel. Invigilators check each candidate against their registration photo on the way into the hall.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

## Getting started

1. Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
2. Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
3. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
4. Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
5. Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## Links

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.
