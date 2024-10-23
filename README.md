# event-entry-compose

A small Compose app that walks a attendee through pick, check and result, with the state held in one ViewModel.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`. Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`). Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync. Plug in an arm64 phone and run the `app` configuration. Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## Questions

### How many people can the gallery hold?

The gallery is SQLite on the device, so thousands is routine. Measure search time on your slowest handset.

### Why Compose for something this small?

Mostly so the state handling is easy to read. The same ViewModel works with Views.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Work in progress. Things move around between releases.

## Files

- `App.kt`
- `CheckViewModel.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`

Related: [idv-agent](https://github.com/faceonlive/idv-agent) runs ID document reading, liveness and 1:1 matching end to end if you want more than the on-device check.
