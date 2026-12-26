# sListen SDKs

sListen is Superroute's SDK for speech recognition for work instructions: push-to-talk, hands-free listening with a wake phrase, codes and numbers read against the task, and voice commands in four levels.

[Download the current release](https://github.com/Goodneo-Solutions/slisten-releases/releases/latest). Check the archives against its SHA256SUMS.

- **Web**: `npm install https://github.com/Goodneo-Solutions/slisten-releases/releases/download/0.1.1/superrouteca-slisten-0.1.1.tgz`
- **Flutter**: extract `slisten_flutter-0.1.1.zip` beside your app's `pubspec.yaml` and run `flutter pub add slisten_flutter --path ./slisten_flutter`.
- **On the device** (optional, Flutter): extract `slisten_device-0.1.1.zip` as well. It adds recognition on the device and tells the person's voice from others. Its README names the models to download.
- **Languages**: English, Chinese (simplified and traditional), French, German, Spanish, Italian, Dutch, Portuguese, Serbian, Hungarian, Polish, Slovak and Czech.
- **Contents**: No recognition model, recorder for Flutter or server is included. Use the recognition of the browser or phone, an engine of your own, or a sListen server.
- **Privacy**: Audio leaves the device only when your policy sets `allowTransfer`, and audio that is taken all the time only with `allowContinuousTransfer`. The SDK stores no audio and no text. A voice template is stored only when the person sets it up, encrypted on that device.
- **State of 0.1.1**: Tested with synthesized speech and recordings. Not verified with a real microphone, on a phone or on a noisy site. Telling voices apart is no identity check.

Guide: https://open.superroute.ca/developer/slisten

The [Superroute SDK License](LICENSE) applies. GitHub's automatic source archives contain only this information.
