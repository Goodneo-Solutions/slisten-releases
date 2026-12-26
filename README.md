# sListen SDKs

sListen is Superroute's SDK for speech recognition for work instructions: push-to-talk, codes and numbers read against the task, and voice commands in four levels.

[Download the current release](https://github.com/Goodneo-Solutions/slisten-releases/releases/latest). Check the archives against its SHA256SUMS.

- **Web**: `npm install https://github.com/Goodneo-Solutions/slisten-releases/releases/download/0.1.0/superrouteca-slisten-0.1.0.tgz`
- **Flutter**: extract `slisten_flutter-0.1.0.zip` beside your app's `pubspec.yaml` and run `flutter pub add slisten_flutter --path ./slisten_flutter`.
- **Contents**: No recognition model, recorder for Flutter or server is included. Use the recognition of the browser or phone, an engine of your own, or a sListen server.
- **Privacy**: Audio leaves the device only when your policy sets `allowTransfer`. The SDK stores nothing.
- **State of 0.1.0**: Not verified with a real microphone, on a phone or in noise.

Guide: https://open.superroute.ca/developer/slisten

The [Superroute SDK License](LICENSE) applies. GitHub's automatic source archives contain only this information.
