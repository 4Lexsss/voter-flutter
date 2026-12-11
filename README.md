# Flutter: Registration liveness

Checks that someone registering online is physically in front of the camera. I put this together in Dart for Flutter.

A short live capture, then a liveness verdict. Printed photos and screen replays should fail.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Things to know

The gallery lives on the device, so enrolled faces are gone after an uninstall.

I tested this on a couple of devices only. Your results may differ.
